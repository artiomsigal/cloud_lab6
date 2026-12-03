# Лабораторная работа №6. Балансировка нагрузки и Auto Scaling

**ФИО** — Артем Сигал  
**Группа** — Ia2403  

![Планируемая архитектура ЛР №6](architecture.png)

![Редактируемая схема Draw.io](architecture.drawio)

## Подготовка и квоты

Перед запуском через AWS CLI в CloudShell квота On-Demand Standard составила 32 vCPU. Запущенных и запускаемых EC2 в момент проверки было 0. Четыре `t3.micro` требуют 8 vCPU. В регионе были заняты 1 из 50 ALB, 1 из 3000 целевых групп и 0 из 500 групп Auto Scaling.

В VPC `timecapsule-dev-vpc` (`10.24.0.0/16`) подтверждены `timecapsule-dev-public-a` в `eu-central-1a` и `timecapsule-dev-public-b` в `eu-central-1b`. В обеих подсетях был активный маршрут `0.0.0.0/0` через Internet Gateway, по 250 свободных адресов и включённое автоматическое назначение публичного IPv4.

## 1. Балансировщик

| Ресурс | Настройка |
| --- | --- |
| `lab6-tg` | Target type `Instances`, HTTP `80`, VPC из ЛР3, проверка HTTP `/health` каждые 10 секунд |
| `lab6-alb-sg` | Входящий TCP `80` из `0.0.0.0/0` |
| `lab6-alb` | Application Load Balancer, `Internet-facing`, `public-a` и `public-b` |
| Listener | HTTP `80` → `lab6-tg` |

В AWS созданы `lab6-alb`, `lab6-tg`, listener и две группы безопасности. DNS-имя `lab6-alb-29303220.eu-central-1.elb.amazonaws.com`. Перед созданием Auto Scaling в целевой группе зарегистрировано 0 экземпляров.

```bash
curl -sS -i "http://$ALB/"
```

**Какой ответ вернул ALB и почему?** В `08:22:31 UTC` ALB вернул `HTTP/1.1 503 Service Temporarily Unavailable` с заголовком `Server: awselb/2.0`. Listener уже принимал запросы, а целевая группа была пуста. Первая попытка открыть DNS в браузере попала в период `provisioning`, когда имя ещё не разрешалось. Фактический HTTP-ответ после активации получен через `curl` из CloudShell. ![Диагностика HTTP-ошибок ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)

**Зачем две подсети?** ALB размещает узлы в двух зонах доступности. Если одна зона выйдет из строя, узел и здоровые серверы в другой зоне смогут продолжить обслуживание. Для регионального ALB AWS требует включить минимум две зоны. ![Подсети и зоны ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-subnets.html)

![Конфигурация ALB, listener, целевой группы и правил доступа](screenshots/task1-configuration.png) · ![Настройки Health checks в консоли EC2](screenshots/task1-health-check.png) · ![Метрика `HTTPCode_ELB_503_Count` до запуска EC2](screenshots/task1-http-503.png)

Основные команды создания, где `$vpc`, `$public_a`, `$public_b`, `$alb_sg`, `$tg` и `$alb` — идентификаторы соответствующих ресурсов AWS:

```bash
aws elbv2 create-target-group --name lab6-tg --target-type instance \
  --protocol HTTP --port 80 --vpc-id "$vpc" --health-check-protocol HTTP \
  --health-check-path /health --health-check-interval-seconds 10 \
  --tags Key=Lab,Value=lab6
aws elbv2 create-load-balancer --name lab6-alb --type application \
  --scheme internet-facing --ip-address-type ipv4 \
  --subnets "$public_a" "$public_b" --security-groups "$alb_sg" \
  --tags Key=Lab,Value=lab6
aws elbv2 create-listener --load-balancer-arn "$alb" --protocol HTTP --port 80 \
  --default-actions "Type=forward,TargetGroupArn=$tg" --tags Key=Lab,Value=lab6
```

## 2. Группа Auto Scaling

| Ресурс | Настройка |
| --- | --- |
| `lab6-web-sg` | Входящий TCP `80` от `lab6-alb-sg` |
| `lab6-lt` | Amazon Linux 2023 x86_64 (`ami-05c004dfbe7bcbe3a`), `t3.micro`, `yournickname-keypair`, `lab6-web-sg`, обязательный IMDSv2, режим CPU Credits `standard` |
| `lab6-asg` | Подсети `public-a` и `public-b`, привязка `lab6-tg`, проверки ELB, grace period 180 с, прогрев 90 с |
| Ёмкость | Desired `2`, minimum `2`, maximum `4` |
| `lab6-requests-per-target` | Target tracking по `ALBRequestCountPerTarget`, целевое значение `50` |

User data для запуска Nginx и вывода имени сервера и зоны:

```bash
#!/bin/bash
dnf install -y nginx
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/availability-zone)
echo "<h1>$(hostname)</h1><p>Zone: $AZ</p>" > /usr/share/nginx/html/index.html
echo "OK" > /usr/share/nginx/html/health
systemctl enable --now nginx
```

**Чем группа Auto Scaling отличается от целевой группы?** Auto Scaling управляет количеством и жизненным циклом EC2, запускает и заменяет экземпляры. Целевая группа хранит зарегистрированные цели, определяет порт и проверку здоровья и позволяет ALB выбирать сервер для запроса.

**Почему в шаблоне нет подсети?** Одна версия шаблона задаёт общую конфигурацию сервера. При запуске ASG выбирает подсеть из собственного списка, чтобы распределить экземпляры между зонами и иметь возможность запустить замену в доступной зоне.

Цели `i-00e2a3af66bfe893e` и `i-0d154379d9eda139b` перешли в `healthy`, а оба экземпляра ASG — в `InService`. Первые попытки запуска закончились ошибкой назначения служебной роли AWS. При автоматическом повторе в `08:24:16 UTC` экземпляры успешно запустились. Повторные HTTP-запросы через один DNS-адрес вернули имена `ip-10-24-0-55.eu-central-1.compute.internal` в `eu-central-1a` и `ip-10-24-1-28.eu-central-1.compute.internal` в `eu-central-1b`. Запрос `/health` вернул `OK`. Встроенный браузер заблокировал открытие HTTP-адреса, поэтому обращения к приложению зафиксированы из CloudShell. ![Шаблон, Target Tracking и ответы двух целей](screenshots/task2-healthy-targets.png)

Для группы использована версия `1` шаблона `lab6-lt`. В политике `tracking.json` параметр `ResourceLabel` составлен из путей ALB и целевой группы без префиксов ARN.

```bash
aws autoscaling create-auto-scaling-group --auto-scaling-group-name lab6-asg \
  --launch-template "LaunchTemplateId=$lt,Version=1" \
  --min-size 2 --max-size 4 --desired-capacity 2 \
  --vpc-zone-identifier "$public_a,$public_b" --target-group-arns "$tg" \
  --health-check-type ELB --health-check-grace-period 180 \
  --default-instance-warmup 90 --tags 'Key=Lab,Value=lab6,PropagateAtLaunch=true'
aws autoscaling put-scaling-policy --auto-scaling-group-name lab6-asg \
  --policy-name lab6-requests-per-target --policy-type TargetTrackingScaling \
  --target-tracking-configuration file://tracking.json
aws elbv2 describe-target-health --target-group-arn "$tg"
```

## 3. Нагрузка

Нагрузка запущена из AWS CloudShell отдельным фоновым процессом. Цикл `curl` работал 600 секунд. Пауза 0,13 секунды ограничивала темп и позволяла удерживать его приблизительно одинаковым при изменении числа экземпляров. Ниже основной цикл, в запуске дополнительно сохранялись время и счётчики HTTP-ответов.

```bash
end=$((SECONDS+600))
while [ "$SECONDS" -lt "$end" ]; do
  curl -s --connect-timeout 2 --max-time 3 -o /dev/null "http://$ALB/"
  sleep 0.13
done
```

Тест шёл с `09:04:45` до `09:14:45 UTC`. CloudShell отправил 4209 запросов и получил 4209 ответов `200`. AlarmHigh перешла из `OK` в `ALARM` в `09:09:57 UTC`. В Activity указана та же тревога и политика `lab6-requests-per-target`, которая изменила Desired Capacity с 2 до 4. В `09:10:08 UTC` группа начала добавлять `i-06c4984e652a08ab4` и `i-0ca0f8a49ad066bba`. К `09:12:53 UTC` все четыре цели были `healthy`. ![Начало теста](screenshots/task3-load-start.png) · ![История AlarmHigh](screenshots/task3-alarm-high-history.png) · ![Причина масштабирования в Activity](screenshots/task3-scale-out-activity.png) · ![Четыре здоровые цели](screenshots/task3-four-healthy.png) · ![Итоговый счётчик](screenshots/task3-load-finished.png)

После окончания нагрузки CloudShell отправлял один контрольный запрос примерно каждые пять секунд. Это дало CloudWatch поминутные точки вместо пробелов в данных. AlarmHigh вернулась в `OK` в `09:18:57 UTC`.

AlarmLow перешла в `ALARM` в `09:32:14 UTC`, через 17 минут 29 секунд после окончания нагрузки. В `09:32:15 UTC` сработала политика `4 → 3`, а в `09:33:41 UTC` — `3 → 2`. В `09:34:28 UTC` Desired Capacity и число экземпляров `InService` уже равнялись двум. Две дополнительные цели ещё проходили `draining`. Для вывода цели настроено 300 секунд на завершение активных соединений. В `09:39:13 UTC` оба дополнительных EC2 имели статус `terminated`, а в `lab6-tg` осталось две цели, обе `healthy`. В `09:40:07 UTC` сама ASG также показывала ровно два экземпляра. ![История AlarmLow](screenshots/task3-alarm-low-history.png) · ![Два шага уменьшения в Activity](screenshots/task3-scale-in-activity.png) · ![Возврат к двум экземплярам и двум здоровым целям](screenshots/task3-return-to-two.png)

| Минута UTC | `RequestCount` | `RequestCountPerTarget` | `HealthyHostCount` |
| --- | ---: | ---: | ---: |
| 09:07 | 422 | 211 | 2 |
| 09:10 | 420 | 210 | 2 |
| 09:11 | 422 | 174,17 | 4 |
| 09:12 | 421 | 105,25 | 4 |
| 09:13 | 422 | 105,50 | 4 |
| 09:15 | 12 | 3 | 4 |

`RequestCount` и `RequestCountPerTarget` запрошены со статистикой `Sum` за 60 с и измерениями `LoadBalancer` и `TargetGroup`. Для `HealthyHostCount` использована статистика `Minimum`. `09:11 UTC` — переходная минута, в течение которой новые цели начали принимать запросы. ![График CloudWatch](screenshots/task3-cloudwatch-graph.png) · ![Поминутный вывод CloudWatch](screenshots/task3-metric-values.png) · ![Метрики ALB в документации AWS](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html)

**Сколько серверов запустила ASG и почему максимум четыре?** Группа добавила два экземпляра к исходным двум. `MaxSize=4` ограничил суммарную ёмкость четырьмя EC2 даже при превышении целевого значения метрики.

**Почему метрика упала при той же нагрузке?** `RequestCountPerTarget` делит число запросов на число здоровых целей. При 422 запросах за минуту CloudWatch показал 211 на цель с двумя серверами и 105,50 с четырьмя. ![Определение метрики](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html)

**Почему добавление быстрее удаления?** Для AlarmHigh AWS установил `RequestCountPerTarget > 50` в течение трёх минутных точек из трёх. Для AlarmLow требуется `RequestCountPerTarget < 35` в течение пятнадцати минутных точек из пятнадцати. Быстрое добавление ёмкости сокращает время перегрузки, длинное окно уменьшения защищает от реакции на короткий спад. Прогрев новых экземпляров также откладывает масштабирование вниз. ![Target tracking для EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html)

## Сводка ресурсов и очистка

В `eu-central-1` созданы `lab6-alb` с HTTP listener, `lab6-tg`, `lab6-alb-sg`, `lab6-web-sg`, `lab6-lt` и `lab6-asg` с политикой `lab6-requests-per-target`. На созданных ресурсах проверен тег `Lab=lab6`, включая listener и корневые EBS-тома `lab6-root`. Экземпляры получают этот тег из конфигурации запуска. CloudWatch управляет двумя тревогами Target Tracking автоматически. ![Проверка тегов](screenshots/task3-resource-tags.png)

Очистка выполнена после подтверждения владельца аккаунта. Проверка в `eu-central-1` в `09:47:58 UTC` показала нулевые счётчики для ASG, ALB, целевой группы, шаблона, групп безопасности, незавершённых EC2, EBS-томов и тревог Target Tracking. ![Итоговая проверка в CloudShell](screenshots/task4-cleanup.png)

- [x] Удалён `lab6-asg`. Оба оставшихся EC2 завершены, их корневые EBS-тома удалены.
- [x] Удалён `lab6-alb` с HTTP listener. После отвязки listener удалена `lab6-tg`.
- [x] Удалены `lab6-lt`, `lab6-web-sg` и `lab6-alb-sg`.
- [x] Подтверждено автоматическое удаление обеих тревог Target Tracking. VPC из ЛР3, две публичные подсети, пара ключей и отдельный `schedule-alb-artiom-sigal` доступны в аккаунте.