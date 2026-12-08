# Лабораторная работа П08. Docker Compose: многоконтейнерный сервис и мониторинг

## Структура проекта

В домашнем каталоге виртуальной машины созданы два независимых проекта:

```text
~
├── devops9compose/
│   ├── app.py
│   ├── requirements.txt
│   ├── dockerfile
│   └── compose.yaml
│
└── devops9prom/
    ├── compose.yaml
    ├── grafana/
    │   └── datasource.yml
    └── prometheus/
        └── prometheus.yml
```

## 1. Развёртывание Flask и Redis

### 1.1. Назначение сервисов

В первом проекте используются два сервиса:

- `web` — веб-приложение Flask. Образ собирается локально из файла `dockerfile`.
- `redis` — база данных Redis, используемая приложением для хранения счётчика посещений.

Контейнер Flask обращается к Redis по имени сервиса `redis` внутри сети Compose. Порт приложения `5000` опубликован на хосте как `8000`.

### 1.2. Файл `compose.yaml`

```yaml
services:
  web:
    build: .
    ports:
      - "8000:5000"

  redis:
    image: "redis:alpine"
```

### 1.3. Запуск проекта

Команды выполнялись из каталога `~/devops9compose`:

```bash
cd ~/devops9compose
docker compose up -d --build
docker compose ps
```

Для проверки приложения использовался запрос:

```bash
curl http://127.0.0.1:8000
```

Приложение возвращало приветствие, количество посещений и имя контейнера. Счётчик хранится в Redis и увеличивается при обращении к главной странице.

### 1.4. Дополнительная метрика Flask

В приложение добавлен маршрут `/metrics`, который возвращает счётчик посещений в текстовом формате Prometheus.

Проверка выполнялась командой:

```bash
curl http://127.0.0.1:8000/metrics
```

Полученный ответ:

```text
# HELP view_count Flask-Redis-App visit counter
# TYPE view_count counter
view_count{service="Flask-Redis-App"} 7
```

Значение счётчика может отличаться при повторном запуске, так как оно зависит от числа обращений к приложению.

## 2. Развёртывание Prometheus и Grafana

### 2.1. Назначение сервисов

Во втором проекте развёрнуты Prometheus и Grafana:

- Prometheus собирает метрики и предоставляет интерфейс на порту `9090`.
- Grafana подключается к Prometheus как к источнику данных и отображает метрики на дашбордах. Веб-интерфейс доступен на порту `3000`.

### 2.2. Файл `compose.yaml`

В Compose описаны два сервиса и два именованных тома для сохранения данных:

```yaml
services:
  prometheus:
    image: prom/prometheus
    container_name: prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
    ports:
      - "9090:9090"
    restart: unless-stopped
    volumes:
      - ./prometheus:/etc/prometheus
      - prom_data:/prometheus

  grafana:
    image: grafana/grafana
    container_name: grafana
    ports:
      - "3000:3000"
    restart: unless-stopped
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=grafana
    volumes:
      - ./grafana:/etc/grafana/provisioning/datasources
      - grafana_data:/var/lib/grafana

  blackbox:
    image: prom/blackbox-exporter
    container_name: blackbox
    ports:
      - "9115:9115"
    restart: unless-stopped

volumes:
  prom_data:
  grafana_data:
```

### 2.3. Конфигурация источника данных Grafana

Файл `grafana/datasource.yml`:

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    url: http://prometheus:9090
    isDefault: true
    access: proxy
    editable: true
```

Благодаря этой конфигурации Prometheus автоматически добавляется в Grafana как источник данных по адресу `http://prometheus:9090`.

### 2.4. Конфигурация Prometheus и Blackbox Exporter

Файл `prometheus/prometheus.yml` содержит настройки сбора метрик. В конфигурации используются задания:

- `prometheus` — сбор метрик самого Prometheus;
- `blackbox-http` — проверка доступности HTTP-адресов через Blackbox Exporter.

Фрагмент конфигурации Blackbox:

```yaml
  - job_name: blackbox-http
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets:
          - http://10.0.2.15:8000
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox:9115
```

Адрес `10.0.2.15` — адрес виртуальной машины, использованный при проверке Flask. При изменении IP-адреса его необходимо заменить в конфигурации.

### 2.5. Запуск и проверка

Команды выполнялись из каталога `~/devops9prom`:

```bash
cd ~/devops9prom
docker compose up -d
docker compose ps
```

Для проверки состояния целей использовалась страница Prometheus:

```text
http://localhost:9090/targets
```

В переданном скриншоте Prometheus задания `prometheus` и `blackbox-http` имели состояние `UP`. Для Blackbox в качестве проверяемой цели указан Flask `http://10.0.2.15:8000`.

### 2.6. Grafana и Dashboard

В Grafana открыт веб-интерфейс по адресу:

```text
http://localhost:3000
```

Для визуализации результатов импортирован Dashboard с номером `13659` — Blackbox Exporter (HTTP prober). На дашборде отображаются HTTP-статус, HTTP-код ответа и длительность проверки.

По предоставленному скриншоту:

- Flask `http://10.0.2.15:8000` — `UP`, HTTP-код `200`;
- `https://student.psu.ru` — `UP`, HTTP-код `200`;
- `https://etis.psu.ru` — `DOWN` на момент снятия скриншота.

Состояние внешнего адреса `etis.psu.ru` не влияет на результат проверки локального Flask-приложения.

## 3. Дополнительное задание: собственная метрика Flask

В Flask реализована конечная точка `/metrics`, которая публикует счётчик посещений:

```text
view_count{service="Flask-Redis-App"} <значение>
```

Факт выдачи метрики подтверждён прямым запросом `curl` к Flask: приложение вернуло метрику `view_count` со значением `7` на момент проверки.

Для завершения сбора этой метрики Prometheus в `prometheus/prometheus.yml` должно присутствовать отдельное задание:

```yaml
  - job_name: view_total
    metrics_path: /metrics
    scrape_interval: 15s
    scrape_timeout: 10s
    static_configs:
      - targets: ['10.0.2.15:8000']
        labels:
          service: 'Flask-Redis-App'
```

После изменения конфигурации необходимо проверить её и перезапустить Prometheus:

```bash
docker compose exec prometheus promtool check config /etc/prometheus/prometheus.yml
docker compose restart prometheus
```

Затем следует открыть `http://localhost:9090/targets` и убедиться, что задание `view_total` имеет состояние `UP`.

**Статус проверки на момент подготовки отчёта:** выдача `/metrics` самим Flask подтверждена. На последнем предоставленном скриншоте страницы Targets видны `prometheus` и `blackbox-http`, но отдельное задание `view_total` не отображается. Поэтому успешный сбор пользовательской метрики Prometheus и построение графика посещений в Grafana в этом отчёте не отмечаются как подтверждённые.

## 4. Запрос для графика посещений в Grafana

После появления `view_total` со статусом `UP` в Grafana можно добавить панель типа **Time series** с запросом PromQL:

```promql
rate(view_count{service="Flask-Redis-App"}[30s])
```

Название панели: `Visits per second`.

Для появления изменений необходимо несколько раз открыть главную страницу Flask и дождаться нескольких циклов сбора метрик Prometheus:

```bash
curl http://127.0.0.1:8000
curl http://127.0.0.1:8000
curl http://127.0.0.1:8000
```

## 5. Основные команды Docker Compose

Использованные в работе команды:

```bash
# Запустить сервисы в фоновом режиме
docker compose up -d

# Посмотреть состояние сервисов
docker compose ps

# Посмотреть логи сервисов
docker compose logs

# Остановить и удалить контейнеры и сеть проекта
docker compose down

# Пересобрать и запустить сервисы
docker compose up -d --build
```

Команды `docker compose` выполняются в каталоге соответствующего проекта, где расположен `compose.yaml`.

## 6. Вывод

В ходе лабораторной работы были созданы два независимых Compose-проекта. Первый проект объединяет Flask и Redis: веб-приложение использует Redis для хранения счётчика посещений. Во втором проекте развёрнуты Prometheus, Grafana и Blackbox Exporter. Настроена проверка доступности Flask по HTTP, а в Grafana импортирован дашборд Blackbox Exporter.


