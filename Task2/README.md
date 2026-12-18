# Task2 · Динамическое масштабирование (HPA по памяти)

## Состав

| Файл | Назначение |
|---|---|
| `deployment.yaml` | Deployment `insuretech-app`: `replicas: 1`, официальный образ `scaletestapp`, `requests.memory: 10Mi`, `limits.memory: 30Mi` |
| `service.yaml` | Service `insuretech-app` (ClusterIP, порт `8080`) |
| `hpa.yaml` | HPA `autoscaling/v2`: утилизация `memory` 80%, `minReplicas: 1`, `maxReplicas: 10` |
| `locustfile.py` | Нагрузочный сценарий Locust: `GET /` |
| `screenshots/hpa-scale-log.txt` | Лог проверки: рост реплик 1 → 2 под нагрузкой, событие HPA `SuccessfulRescale` |

## Требования

- Docker
- Minikube
- kubectl
- Python + Locust (опционально, для нагрузки)

## 1. Запуск кластера

```bash
minikube start --driver=docker
minikube addons enable metrics-server
kubectl get pods -n kube-system | grep metrics-server   # должен быть Running
```

## 2. Образ приложения

Используется официальный образ `ghcr.io/yandex-praktikum/scaletestapp:latest`
(приложение на Go: `GET /` — идентификатор пода, `GET /metrics` — метрики Prometheus).

Вариант А — напрямую из GHCR (если registry доступен):

```bash
docker pull ghcr.io/yandex-praktikum/scaletestapp:latest
minikube image load ghcr.io/yandex-praktikum/scaletestapp:latest
```

Вариант Б — сборка из исходников (использовано в этой среде, т.к. pull из GHCR
отклоняется без аутентификации):

```bash
git clone https://github.com/yandex-praktikum/scaletestapp
cd scaletestapp
docker build -t scaletestapp:v1 .
docker tag scaletestapp:v1 ghcr.io/yandex-praktikum/scaletestapp:latest
minikube image load ghcr.io/yandex-praktikum/scaletestapp:latest
```

## 3. Деплой

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa.yaml
```

Проверить, что всё поднялось:

```bash
kubectl get deploy,pods,svc,hpa -l app=insuretech-app
kubectl get hpa insuretech-app
```

Ожидаемо: 1 под `Running`, HPA видит утилизацию памяти ниже 80%, реплика 1.

## 4. Проверка приложения

```bash
kubectl port-forward svc/insuretech-app 8080:8080
```

В другом терминале:

```bash
curl http://localhost:8080/          # Идентификатор пода: <имя пода>
curl http://localhost:8080/metrics   # http_requests_total
```

## 5. Нагрузочное тестирование

### Вариант А — Locust (по заданию)

```bash
pip install locust
kubectl port-forward svc/insuretech-app 8080:8080
locust -f locustfile.py --host http://localhost:8080
```

Веб-интерфейс: `http://localhost:8089` — задать число пользователей (например, 400)
и начать тест.

Без веб-интерфейса:

```bash
locust -f locustfile.py --host http://localhost:8080 --headless -u 400 -r 50 -t 5m
```

### Вариант Б — нагрузка изнутри кластера (если Python недоступен)

В среде, где снимались доказательства, Python/Locust отсутствовали, поэтому
использовался эквивалентный Job-под в кластере, который шлёт `GET /` на
`http://insuretech-app.default.svc.cluster.local:8080/` с concurrency 400.
Именно этот прогон зафиксирован в `screenshots/hpa-scale-log.txt`.

## 6. Наблюдение за масштабированием

В отдельных терминалах:

```bash
kubectl get hpa insuretech-app -w
kubectl get pods -l app=insuretech-app -w
```

Во время нагрузки:

- утилизация памяти растёт с ~17% до 88–92% от `requests.memory` (порог 80%);
- HPA увеличивает реплики: **1 → 2**;
- в событиях HPA появляется `SuccessfulRescale: New size: 2; reason: memory resource utilization ... above target`.

После снятия нагрузки утилизация опускается до ~49%. Обратный спад 2 → 1 по формуле
HPA требует средней утилизации ниже 40% (для `ceil(2 * util / 0.8) <= 1`), поэтому
реплика 2 может остаться — это штатное поведение HPA.

События HPA:

```bash
kubectl describe hpa insuretech-app
```

## 7. Очистка

```bash
kubectl delete -f hpa.yaml -f deployment.yaml -f service.yaml
# при необходимости
minikube stop
```

## Примечание по `requests.memory`

В задании задан лимит памяти `30Mi`; `requests.memory: 10Mi` подобрано так, чтобы
порог 80% (8Mi) реально достигался под нагрузкой. Официальный `scaletestapp` — лёгкий
Go-сервис, и при `requests.memory: 20Mi` его утилизация под нагрузкой не превышала
~44%, поэтому HPA не срабатывал бы.
