# Task2 · Динамическое масштабирование (HPA по памяти)

> Все команды ниже — сквозные: выполняйте их по порядку из каталога `Task2`.
> Перейти в него из корня репозитория (если репозиторий лежит в другом месте —
> подставьте свой путь):

```powershell
# Перейти в каталог Task2 с манифестами
cd C:\Project\lern\ya-architecture\architecture-insuretech\Task2
```

## Состав

| Файл | Назначение |
|---|---|
| `deployment.yaml` | Deployment `insuretech-app`: `replicas: 1`, официальный образ `scaletestapp`, `requests.memory: 10Mi`, `limits.memory: 30Mi` |
| `service.yaml` | Service `insuretech-app` (ClusterIP, порт `8080`) |
| `hpa.yaml` | HPA `autoscaling/v2`: утилизация `memory` 80%, `minReplicas: 1`, `maxReplicas: 10` |
| `locustfile.py` | Нагрузочный сценарий Locust: `GET /` |
| `screenshots/hpa-scale-log.txt` | Лог проверки: рост реплик 1 → 2 под нагрузкой, событие HPA `SuccessfulRescale` |

## Требования

- Docker — среда для запуска Minikube
- Minikube — локальный кластер Kubernetes
- kubectl — CLI для управления кластером
- Python 3 + Locust (опционально) — для генерации нагрузки; Python должен быть настоящим (с python.org или winget), а не заглушкой Microsoft Store

## 1. Запуск кластера

```powershell
# Запустить локальный кластер Minikube на драйвере Docker
minikube start --driver=docker
# Включить metrics-server — источник метрик CPU/памяти для HPA
minikube addons enable metrics-server
# Проверить, что metrics-server запущен (статус Running)
kubectl get pods -n kube-system -l k8s-app=metrics-server
```

## 2. Образ приложения

Используется официальный образ `ghcr.io/yandex-praktikum/scaletestapp:latest`
(приложение на Go: `GET /` — идентификатор пода, `GET /metrics` — метрики Prometheus).
Выберите один из вариантов — А или Б.

Вариант А — напрямую из GHCR (если registry доступен):

```powershell
# Скачать официальный образ из GitHub Container Registry
docker pull ghcr.io/yandex-praktikum/scaletestapp:latest
# Загрузить скачанный образ внутрь Minikube, чтобы кластер его видел
minikube image load ghcr.io/yandex-praktikum/scaletestapp:latest
```

Вариант Б — сборка из исходников (использовано в этой среде, т.к. pull из GHCR
отклоняется без аутентификации). Клон создаётся в `Task2\scaletestapp`
и игнорируется git:

```powershell
# Склонировать публичный репозиторий тестового приложения в папку scaletestapp
git clone https://github.com/yandex-praktikum/scaletestapp scaletestapp
# Перейти в каталог с исходниками и Dockerfile
cd scaletestapp
# Собрать Docker-образ из исходников с локальным тегом
docker build -t scaletestapp:v1 .
# Присвоить образу официальное имя, которое указано в deployment.yaml
docker tag scaletestapp:v1 ghcr.io/yandex-praktikum/scaletestapp:latest
# Загрузить образ внутрь Minikube
minikube image load ghcr.io/yandex-praktikum/scaletestapp:latest
# Вернуться обратно в каталог Task2
cd ..
```

## 3. Деплой

```powershell
# Создать Deployment (1 под с приложением, лимит памяти 30Mi)
kubectl apply -f deployment.yaml
# Создать Service (ClusterIP, порт 8080)
kubectl apply -f service.yaml
# Создать HPA (память 80%, реплики от 1 до 10)
kubectl apply -f hpa.yaml
```

Проверить, что всё поднялось:

```powershell
# Показать Deployment, поды, Service и HPA с меткой app=insuretech-app
kubectl get deploy,pods,svc,hpa -l app=insuretech-app
# Показать отдельно HPA: цели, min/max и текущее число реплик
kubectl get hpa insuretech-app
```

Ожидаемо: 1 под `Running`, HPA видит утилизацию памяти ниже 80%, реплика 1.

## 4. Проверка приложения

В первом терминале (из каталога `Task2`, держать открытым):

```powershell
# Пробросить порт 8080 Service на localhost:8080
kubectl port-forward svc/insuretech-app 8080:8080
```

Во втором терминале (в Windows PowerShell используйте `curl.exe`, т.к. `curl` — алиас `Invoke-WebRequest`):

```powershell
# Проверить корневой эндпоинт — вернёт идентификатор пода
curl.exe http://localhost:8080/
# Проверить метрики Prometheus — содержит http_requests_total
curl.exe http://localhost:8080/metrics
```

## 5. Нагрузочное тестирование

### Вариант А — Locust (по заданию)

Установка Locust (один раз):

```powershell
# Установить Locust (используйте python -m pip, если команда pip не находится)
python -m pip install locust
```

Если Python не установлен (ошибки `pip`, `python` не найдены), установите его и
откройте новый терминал:

```powershell
# Windows: установить Python через winget (или взять установщик с python.org, отметив "Add python.exe to PATH")
winget install --exact --id Python.Python.3.12
# Проверить установку
python --version
```

> Если после установки `python --version` выводит просто `Python` (или открывает Microsoft Store),
> значит в PATH раньше стоит заглушка из `WindowsApps`. Откройте новый терминал; если не помогло —
> отключите псевдонимы `python.exe` и `python3.exe` в «Параметры → Приложения → Дополнительные
> параметры приложений → Псевдонимы выполнения приложений» либо вызывайте Python по полному пути:
> `& "$env:LOCALAPPDATA\Programs\Python\Python312\python.exe" -m pip install locust`.

Запуск нагрузки. В первом терминале (из каталога `Task2`, держать открытым):

```powershell
# Пробросить Service на localhost:8080 для доступа Locust
kubectl port-forward svc/insuretech-app 8080:8080
```

Во втором терминале (перейти в каталог `Task2` и держать открытым):

```powershell
# Перейти в каталог Task2 (из корня репозитория)
cd C:\Project\lern\ya-architecture\architecture-insuretech\Task2
# Запустить Locust с веб-интерфейсом и указать адрес приложения
locust -f locustfile.py --host http://localhost:8080
```

Веб-интерфейс: `http://localhost:8089` — задать число пользователей (например, 400)
и начать тест.

> `http://localhost:8089` — это веб-интерфейс Locust. Он открывается, только пока
> в отдельном терминале запущен `locust` без флага `--headless`, а в другом терминале
> продолжает работать `kubectl port-forward svc/insuretech-app 8080:8080`.
> Если `locust` не запущен/не установлен или запущен с `--headless`, порт 8089
> никто не слушает и браузер покажет «не найдено».

Без веб-интерфейса (вместо команды выше):

```powershell
# Headless-режим: 400 пользователей, +50 пользователей/с, длительность 5 минут
locust -f locustfile.py --host http://localhost:8080 --headless -u 400 -r 50 -t 5m
```

### Вариант Б — нагрузка изнутри кластера (если Python недоступен)

В среде, где снимались доказательства, Python/Locust отсутствовали, поэтому
использовался эквивалентный Job-под в кластере, который шлёт `GET /` на
`http://insuretech-app.default.svc.cluster.local:8080/` с concurrency 400.
Именно этот прогон зафиксирован в `screenshots/hpa-scale-log.txt`.

## 6. Наблюдение за масштабированием

В отдельных терминалах (можно из любого каталога):

```powershell
# Следить за HPA в реальном времени (цель / текущая утилизация / реплики)
kubectl get hpa insuretech-app -w
# Следить за подами приложения в реальном времени (видны новые поды при масштабировании)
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

```powershell
# Показать подробности и события HPA, включая SuccessfulRescale
kubectl describe hpa insuretech-app
```

## 7. Очистка

Из каталога `Task2`:

```powershell
# Удалить созданные HPA, Deployment и Service
kubectl delete -f hpa.yaml -f deployment.yaml -f service.yaml
# Остановить локальный кластер Minikube (при необходимости)
minikube stop
# Удалить склонированный репозиторий с исходниками (если он больше не нужен)
Remove-Item -Recurse -Force .\scaletestapp
```

## Примечание по `requests.memory`

В задании задан лимит памяти `30Mi`; `requests.memory: 10Mi` подобрано так, чтобы
порог 80% (8Mi) реально достигался под нагрузкой. Официальный `scaletestapp` — лёгкий
Go-сервис, и при `requests.memory: 20Mi` его утилизация под нагрузкой не превышала
~44%, поэтому HPA не срабатывал бы.
