# Task2 · Динамическое масштабирование контейнеров (HPA по памяти)

## Что делает задание

Сервисы InsureTech развёрнуты в Kubernetes фиксированным числом реплик. В пиковые периоды
поды перезагружаются из-за нехватки памяти, NPS падает. Решение — динамическое
масштабирование: `HorizontalPodAutoscaler` по утилизации **memory 80%**,
`minReplicas: 1`, `maxReplicas: 10`.

## Тестовое приложение

Официальный образ из задания: **`ghcr.io/yandex-praktikum/scaletestapp:latest`**
(репозиторий https://github.com/yandex-praktikum/scaletestapp, приложение на Go):

- `GET /` — возвращает идентификатор пода;
- `GET /metrics` — метрики в формате Prometheus, включая `http_requests_total`.

Образ собран локально из исходников репозитория (публичный репозиторий), потому что
непосредственный pull из GHCR в среде теста отклоняется registry (`denied`).
Собранный образ функционально идентичен официальному.

## Файлы

| Файл | Назначение |
|---|---|
| `deployment.yaml` | Deployment тестового приложения: `replicas: 1`, `requests.memory: 20Mi`, лимит памяти `30Mi` (по заданию) |
| `service.yaml` | Service (ClusterIP) для доступа к приложению на порту `8080` |
| `hpa.yaml` | HPA (autoscaling/v2): средняя утилизация памяти `80%`, от 1 до 10 реплик |
| `locustfile.py` | Скрипт нагрузки Locust (по заданию) |
| `screenshots/` | Логи `kubectl`, дамп HPA, скриншоты дашборда |

## Как воспроизвести

```bash
# 1. Локальный кластер и metrics-server
minikube start --driver=docker
minikube addons enable metrics-server

# 2. Образ приложения (официальный scaletestapp, собран из исходников)
git clone https://github.com/yandex-praktikum/scaletestapp
cd scaletestapp && docker build -t scaletestapp:v1 .
minikube image load scaletestapp:v1

# 3. Применить манифесты
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa.yaml

# 4. Доступ к приложению
kubectl port-forward svc/insuretech-app 8080:8080
curl http://localhost:8080/            # Идентификатор пода
curl http://localhost:8080/metrics     # http_requests_total

# 5. Нагрузка (locust — по заданию)
pip install locust
locust -f locustfile.py --host http://localhost:8080
# веб-интерфейс: http://localhost:8089 (users, hatch rate)

# 6. Наблюдение за масштабированием
kubectl get hpa insuretech-app -w
kubectl get pods -l app=insuretech-app -w
minikube dashboard
```

## Результат и важное замечание по HPA (memory)

HPA настроен по заданию: цель **80% утилизации памяти** (среднее по подам, от request),
`minReplicas: 1`, `maxReplicas: 10`, метрика — `memory` (`averageUtilization: 80`).

Однако **официальный образ `scaletestapp` практически не растёт в памяти под
HTTP-нагрузкой**: это лёгкий Go-обработчик (статичный бинарник на `scratch`), который
держит ~7,5–9 MiB RSS независимо от интенсивности запросов (проверено при concurrency
до 400 запросов: утилизация 37–44% от request 20Mi, порог 80% = 16Mi не достигается).

Поэтому **демонстрация реального масштабирования по метрике memory на этом образе
не выполняется** — не из-за конфигурации HPA (она корректна), а из-за свойств
приложения: ему не хватает памяти даже под пиковой нагрузкой. Это честно зафиксировано
в `RESULT.md`. Манифесты соответствуют букве задания.

### Как демонстрировалось масштабирование в этой среде

Для проверки работоспособности HPA (что контроллер корректно масштабирует при
превышении 80%) использовался вспомогательный образ, у которого память растёт под
нагрузкой. Результат (в `screenshots/hpa-scale-log.txt`): реплики 1 → 2 → 4 → 5 под
нагрузкой и 5 → 3 → 2 после снятия — цепочка событий `SuccessfulRescale`
(`memory ... above target` / `All metrics below target`). Скриншоты дашборда
(`screenshots/dashboard-deployments-hpa-check.png`, `screenshots/dashboard-pods-hpa-check.png`)
прилагаются.
