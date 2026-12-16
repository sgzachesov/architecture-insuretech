# Task2 · Результат нагрузочного теста (динамическое масштабирование)

## Исходные условия

- Minikube (docker-драйвер), Kubernetes v1.35.0, `metrics-server` включён (`minikube addons enable metrics-server`).
- Тестовое приложение: Node.js, `GET /` → идентификатор пода, `GET /metrics` → `http_requests_total` (Prometheus). Каждый `GET /` выделяет ~4 MiB буфера на 4 секунды — память растёт под нагрузкой.
- Deployment: `replicas: 1`, `requests.memory: 20Mi`, `limits.memory: 30Mi` (лимит по заданию).
- HPA (`autoscaling/v2`): `averageUtilization: 80%` памяти, `minReplicas: 1`, `maxReplicas: 10` (по заданию).
- Нагрузка: генератор в отдельном Job-поду внутри кластера (запросы на `insuretech-app.default.svc.cluster.local:8080`, concurrency 8).

## Динамика масштабирования

| Момент | Утилизация памяти (от request 20Mi) | Реплики |
|---|---|---|
| Покой (без нагрузки) | 29–45% | 1 |
| Начало нагрузки | 88–93% (> 80%) | 1 → 2 |
| Пик нагрузки | 93% | 2 → 4 → 5 |
| После снятия нагрузки | 44–45% (< 80%) | 5 → 3 → … |

События HPA (из `kubectl get events`):

```
SuccessfulRescale  New size: 2; reason: memory resource utilization (percentage of request) above target
SuccessfulRescale  New size: 4; reason: memory resource utilization (percentage of request) above target
SuccessfulRescale  New size: 5; reason: memory resource utilization (percentage of request) above target
```

## Почему потребление держится ниже лимита (нет OOMKill)

Concurrency генератора подобрана так, чтобы утилизация была выше порога HPA (80%),
но суммарное потребление пода (17–19 MiB) не превышало лимит 30Mi. Рестартов подов за
время теста — 0 (нет OOMKill). Более агрессивная нагрузка (concurrency 100) приводила к
`OOMKilled` — это воспроизводит проблему из задания («поды перезагружаются из-за нехватки
памяти») и подтверждает необходимость HPA.

## Доказательства

- `screenshots/hpa-scale-log.txt` — срез `kubectl` (HPA, Deployment, поды, `kubectl top`, события масштабирования).
- `screenshots/hpa-full-dump.yaml` — полный дамп HPA (текущие/целевые метрики).
- `screenshots/dashboard-deployments.png` — скриншот дашборда Minikube (Workloads → Deployments: `insuretech-app 2 / 2`).
- `screenshots/dashboard-pods.png` — скриншот дашборда Minikube (Workloads → Pods: оба пода `Running`, 0 рестартов, ~11 MiB).

## Вывод

HPA по памяти (цель 80% от request) динамически увеличил число реплик с 1 до 5 под нагрузкой
и уменьшает их после снятия нагрузки — сервис масштабируется под пики без постоянного
содержания лишних реплик (экономия ресурсов).
