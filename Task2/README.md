# Task2 · Динамическое масштабирование контейнеров (HPA по памяти)

## Что делает задание

Сервисы InsureTech развёрнуты в Kubernetes фиксированным числом реплик. В пиковые периоды
поды перезагружаются из-за нехватки памяти, NPS падает. Решение — динамическое
масштабирование: `HorizontalPodAutoscaler` по утилизации **memory 80%**,
`minReplicas: 1`, `maxReplicas: 10`.

## Файлы

| Файл | Назначение |
|---|---|
| `deployment.yaml` | Deployment тестового приложения: `replicas: 1`, `requests.memory: 20Mi`, лимит памяти `30Mi` |
| `service.yaml` | Service (ClusterIP) для доступа к приложению на порту `8080` |
| `hpa.yaml` | HPA (autoscaling/v2): средняя утилизация памяти `80%`, от 1 до 10 реплик |
| `locustfile.py` | Скрипт нагрузки Locust (по заданию) |
| `screenshots/` | Логи и дампы `kubectl`/скриншоты дашборда, подтверждающие масштабирование |

> Примечание: в среде, где работал тест, Python/Locust не установлены (Windows Store stub).
> Для генерации нагрузки использован эквивалентный сценарий — Job-под внутри кластера,
> выполняющий те же запросы `GET /` к Service по внутреннему DNS. `locustfile.py` добавлен
> по заданию; команда `locust -f locustfile.py --host http://localhost:8080` при наличии
> Python воспроизводит тест извне.

## Как воспроизвести

```bash
# 1. Локальный кластер и metrics-server
minikube start --driver=docker
minikube addons enable metrics-server

# 2. Образ приложения (Node.js, / и /metrics на :8080, растёт в памяти под нагрузкой)
docker build -t insuretech-test-app:v1 .
minikube image load insuretech-test-app:v1

# 3. Применить манифесты
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa.yaml

# 4. Доступ к приложению
kubectl port-forward svc/insuretech-app 8080:8080

# 5. Нагрузка (locust — по заданию; без Python используется генератор в кластере)
pip install locust
locust -f locustfile.py --host http://localhost:8080
# веб-интерфейс: http://localhost:8089 (users, hatch rate)

# 6. Наблюдение за масштабированием
kubectl get hpa insuretech-app -w
kubectl get pods -l app=insuretech-app -w
minikube dashboard
```

## Ожидаемый результат

Под нагрузкой потребление памяти растёт выше 80% от request (`20Mi`), HPA увеличивает число
реплик (вплоть до 10). После снятия нагрузки реплики сокращаются до минимума.

## Результат теста (доказательство)

- Динамика реплик 1 → 2 → 4 → 5 под нагрузкой и 5 → 3 → 2 после её снятия — в `screenshots/hpa-scale-log.txt`.
- Полный дамп HPA с текущими/целевыми метриками — `screenshots/hpa-full-dump.yaml`.
- Скриншоты дашборда Minikube — `screenshots/dashboard-deployments.png`, `screenshots/dashboard-pods.png`.
- Итоговая сводка — в `RESULT.md`.
