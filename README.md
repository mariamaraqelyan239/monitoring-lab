# Лабораторная работа: мониторинг приложения с использованием Prometheus и Grafana

**Студент:** Аракелян М. А.  
**Дисциплина:** ПСИМАД, 4 курс, срез 2

## 1. Тема и цель работы

**Тема:** мониторинг Python-приложения с помощью Prometheus и Grafana, развёрнутых в Docker Compose.

**Цель:** освоить основы мониторинга приложений и получить практические навыки:
- разработки приложения, отдающего метрики в формате Prometheus;
- развёртывания многоконтейнерного стенда с помощью Docker Compose;
- настройки сбора метрик в Prometheus;
- написания запросов на PromQL;
- построения дашборда в Grafana;
- проверки работоспособности системы мониторинга.

## 2. Архитектура стенда

Стенд состоит из трёх контейнеров в общей сети Docker Compose:

```
+------------------+   HTTP /metrics   +------------------+
|  Python          | <---------------- |  Prometheus      |
|  приложение      |     (pull, 5s)    |  prometheus:9090 |
|  app:8000        |                   +--------+---------+
+------------------+                            |
                                                | PromQL
                                                v
                                       +------------------+
                                       |  Grafana         |
                                       |  grafana:3000    |
                                       +------------------+
```

| Сервис | Адрес внутри стенда | Доступ с компьютера |
|---|---|---|
| app | app:8000 | http://localhost:8000/metrics |
| prometheus | prometheus:9090 | http://localhost:9090 |
| grafana | grafana:3000 | http://localhost:3000 |

- **app**: Python-приложение. Генерирует пользовательские метрики и отдаёт их по HTTP на порту 8000.
- **prometheus**: каждые 5 секунд опрашивает `app:8000/metrics` (pull-модель) и сохраняет значения в базе временных рядов.
- **grafana**: обращается к Prometheus по адресу `http://prometheus:9090` и показывает метрики на дашборде.

Контейнеры находят друг друга по именам сервисов через встроенный DNS Docker Compose. Данные Prometheus и Grafana хранятся в томах `prometheus-data` и `grafana-data`.

## 3. Структура проекта

```
monitoring-lab/
├── app.py
├── Dockerfile
├── requirements.txt
├── compose.yaml
├── prometheus.yml
├── screenshots/
└── README.md
```

## 4. Исходный код приложения (`app.py`)

```python
import random
import time

from prometheus_client import (
    Counter,
    Gauge,
    Histogram,
    start_http_server,
)

EVENTS_TOTAL = Counter(
    "lab_events_total",
    "Общее количество сгенерированных событий",
)

TEMPERATURE = Gauge(
    "lab_temperature_celsius",
    "Смоделированная температура в градусах Цельсия",
)

LOAD_PERCENT = Gauge(
    "lab_load_percent",
    "Смоделированная загрузка в процентах",
)

OPERATION_DURATION = Histogram(
    "lab_operation_duration_seconds",
    "Продолжительность выполнения смоделированной операции",
    buckets=(0.01, 0.025, 0.05, 0.1, 0.2, 0.3, 0.5),
)


def main():
    # HTTP-сервер предоставляет метрики на порту 8000.
    start_http_server(8000)

    temperature = 22.0

    while True:
        operation_started = time.monotonic()

        # Имитация выполнения полезной работы.
        time.sleep(random.uniform(0.01, 0.3))

        operation_duration = time.monotonic() - operation_started
        OPERATION_DURATION.observe(operation_duration)
        EVENTS_TOTAL.inc()

        # Случайное изменение температуры в заданных пределах.
        temperature += random.uniform(-0.5, 0.5)
        temperature = max(18.0, min(30.0, temperature))
        TEMPERATURE.set(temperature)

        LOAD_PERCENT.set(random.uniform(5.0, 95.0))

        time.sleep(1)


if __name__ == "__main__":
    main()
```

`requirements.txt`:

```
prometheus-client==0.21.1
```

## 5. Конфигурационные файлы

### Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 8000

CMD ["python", "-u", "app.py"]
```

### compose.yaml

```yaml
services:
  app:
    build:
      context: .
    ports:
      - "8000:8000"
    restart: unless-stopped

  prometheus:
    image: prom/prometheus:v3.0.1
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.retention.time=1d
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    ports:
      - "9090:9090"
    depends_on:
      - app
    restart: unless-stopped

  grafana:
    image: grafana/grafana:11.3.0
    environment:
      GF_SECURITY_ADMIN_USER: admin
      GF_SECURITY_ADMIN_PASSWORD: admin
      GF_USERS_ALLOW_SIGN_UP: "false"
    volumes:
      - grafana-data:/var/lib/grafana
    ports:
      - "3000:3000"
    depends_on:
      - prometheus
    restart: unless-stopped

volumes:
  prometheus-data:
  grafana-data:
```

### prometheus.yml

```yaml
global:
  scrape_interval: 5s
  evaluation_interval: 15s

scrape_configs:
  - job_name: monitoring-lab-app
    static_configs:
      - targets:
          - app:8000
```

## 6. Разработанные метрики

| Метрика | Тип | Назначение |
|---|---|---|
| `lab_events_total` | Counter | Общее количество сгенерированных событий; только растёт |
| `lab_temperature_celsius` | Gauge | Текущая смоделированная температура, случайное блуждание в диапазоне 18–30 °C |
| `lab_load_percent` | Gauge | Текущая смоделированная загрузка, случайное значение 5–95 % |
| `lab_operation_duration_seconds` | Histogram | Распределение длительности операций по корзинам 0.01–0.5 с; даёт ряды `_bucket`, `_sum`, `_count` |

Кроме того, библиотека `prometheus-client` сама отдаёт служебные метрики процесса и Python (`process_*`, `python_*`).

## 7. Запуск и проверка стенда

```bash
cd monitoring-lab
docker compose up -d --build
docker compose ps
```

### 7.1. Три запущенных контейнера (`docker compose ps`)

![docker compose ps](screenshots/01_compose_ps.png)

```
NAME                          IMAGE                    SERVICE      STATUS    PORTS
monitoring-lab-app-1          monitoring-lab-app       app          Up        0.0.0.0:8000->8000/tcp
monitoring-lab-grafana-1      grafana/grafana:11.3.0   grafana      Up        0.0.0.0:3000->3000/tcp
monitoring-lab-prometheus-1   prom/prometheus:v3.0.1   prometheus   Up        0.0.0.0:9090->9090/tcp
```

### 7.2. Эндпоинт метрик приложения (http://localhost:8000/metrics)

![metrics](screenshots/02_metrics.jpg)

При обновлении страницы значения `lab_events_total`, `lab_temperature_celsius` и `lab_load_percent` меняются.

### 7.3. Prometheus: Status → Targets

Задание `monitoring-lab-app` находится в состоянии **UP**.

![targets](screenshots/03_targets.jpg)

### 7.4. Запрос в Prometheus

Запрос `lab_temperature_celsius` за 15 минут показывает, как температура «блуждает» во времени. Резкий спад в конце — перезапуск приложения в самостоятельной части.

![prometheus query](screenshots/04_prometheus_query.jpg)

### 7.5. Подключение Prometheus к Grafana

Источник данных Prometheus с адресом `http://prometheus:9090` проверен кнопкой **Save & test** и подключён успешно.

![datasource](screenshots/05_grafana_datasource.jpg)

### 7.6. Дашборд Grafana «Monitoring Lab»

Временной диапазон: Last 15 minutes; автообновление: 5s. На скриншоте пять обязательных панелей; итоговый вид с дополнительной панелью приведён в разделе 9.

![dashboard](screenshots/06_dashboard.jpg)

## 8. Использованные PromQL-запросы

| Панель | Визуализация | Запрос | Пояснение |
|---|---|---|---|
| Текущая температура | Gauge (°C, 18–30) | `lab_temperature_celsius` | Последнее значение gauge-метрики |
| Смоделированная загрузка | Gauge (%, 0–100) | `lab_load_percent` | Текущая загрузка в процентах |
| Интенсивность генерации событий | Time series | `sum(rate(lab_events_total[1m]))` | Средняя скорость роста счётчика за минуту, то есть событий в секунду (около 0.7–0.8 при паузе ~1.15 с на цикл) |
| Продолжительность операций (p95) | Time series (s) | `histogram_quantile(0.95, sum by (le) (rate(lab_operation_duration_seconds_bucket[5m])))` | Время, за которое укладываются 95 % операций за последние 5 минут. Оценка строится по корзинам гистограммы |
| Общее количество событий | Stat | `lab_events_total` | Накопленное значение счётчика |
| **Средняя продолжительность операции** (доп.) | Time series (s) | `rate(lab_operation_duration_seconds_sum[5m]) / rate(lab_operation_duration_seconds_count[5m])` | Суммарная длительность за 5 минут, делённая на число операций за то же время |

## 9. Самостоятельное задание

### 9.1. Изменение параметров генерации метрики

В `app.py` изменён диапазон смоделированной загрузки: вместо `random.uniform(5.0, 95.0)` теперь `random.uniform(60.0, 95.0)`. Так моделируется рост нагрузки на систему.

```python
LOAD_PERCENT.set(random.uniform(60.0, 95.0))
```

Приложение пересобрано и перезапущено командой:

```bash
docker compose up -d --build app
```

**Что видно на графиках после перезапуска:**
- На графике `lab_load_percent` в Prometheus до изменения (до ~10:01:45) значения разбросаны по всей шкале 5–95 %, а после перезапуска держатся только в полосе 60–95 %. Запрос `min_over_time(lab_load_percent[60s])` спустя минуту после перезапуска вернул ≈ 61.9, а `max_over_time(lab_load_percent[60s])` — ≈ 95.0. Новый диапазон соблюдается.
- Индикатор «Смоделированная загрузка» в Grafana больше не опускается ниже 60 %.
- Контейнер пересоздан, поэтому счётчик `lab_events_total` начал счёт с нуля: на панели «Общее количество событий» значение упало, а график Stat показывает резкий спад. Функция `rate()` распознаёт такой сброс, и панель «Интенсивность генерации событий» продолжает показывать ~0.85 событий/с без провала в отрицательные значения.
- Температура после перезапуска вернулась к начальному значению 22 °C, потому что состояние модели хранится в памяти процесса.

![Загрузка в Prometheus до и после изменения](screenshots/07_load_after_change.jpg)

![Дашборд после изменения, с дополнительной панелью](screenshots/08_dashboard_final.jpg)

### 9.2. Дополнительная панель «Средняя продолжительность операции»

**Назначение:** показать среднее время выполнения одной операции. Перцентиль p95 описывает «хвост» распределения, а среднее — типичное поведение. Если сравнивать оба значения, видно, растут ли все операции целиком или только отдельные выбросы.

**PromQL-запрос:**

```
rate(lab_operation_duration_seconds_sum[5m])
/
rate(lab_operation_duration_seconds_count[5m])
```

`_sum` хранит суммарную длительность всех наблюдений, `_count` — их количество. Отношение скоростей их роста за 5 минут даёт среднюю длительность одной операции в этом окне. Ожидаемое значение около 0.155 с, это середина интервала `uniform(0.01, 0.3)`. Единица измерения: секунды.

## 10. Ответы на контрольные вопросы

**1. Что такое метрика и временной ряд?**  
Метрика — это числовое значение, которое описывает состояние или поведение системы, например температуру, число запросов или время ответа. Временной ряд — последовательность значений одной метрики с отметками времени. В Prometheus ряд однозначно задаётся именем метрики и набором меток (labels).

**2. Чем модель сбора метрик Prometheus отличается от push-модели?**  
Prometheus работает по pull-модели: он сам периодически опрашивает HTTP-эндпоинты приложений (`/metrics`) с заданным `scrape_interval`. В push-модели приложение само отправляет метрики в систему мониторинга. Плюсы pull-модели: сервер мониторинга сам решает, когда и кого опрашивать, а недоступность цели сразу видна (состояние DOWN). Приложению не нужно знать адрес сервера мониторинга, а цель легко проверить вручную в браузере.

**3. Чем метрика типа Counter отличается от Gauge?**  
Counter — монотонно возрастающий счётчик. Его значение только растёт и обнуляется лишь при перезапуске процесса, например общее число событий или запросов. Gauge — произвольное значение, которое может и расти, и уменьшаться, например температура, загрузка или объём памяти.

**4. Для чего используется метрика типа Histogram?**  
Histogram раскладывает наблюдаемые значения (обычно длительности или размеры) по заранее заданным интервалам-корзинам. Она отдаёт ряды `_bucket{le="..."}` с накопленным числом наблюдений, `_sum` и `_count`. По ним можно вычислить перцентили (`histogram_quantile`), среднее значение и долю наблюдений ниже порога, в том числе с агрегацией по нескольким экземплярам приложения.

**5. Почему для расчёта скорости изменения счётчика используется функция rate()?**  
Сырое значение счётчика — это накопленная сумма за всё время работы, и по нему не видно текущей интенсивности. `rate()` вычисляет среднюю скорость роста счётчика в секунду на заданном окне. Кроме того, она корректно учитывает сбросы счётчика при перезапуске приложения: падение значения она воспринимает как сброс, а не как отрицательный прирост.

**6. Чем функции rate() и increase() отличаются друг от друга?**  
`rate(x[5m])` возвращает среднюю скорость роста в единицах в секунду. `increase(x[5m])` возвращает абсолютный прирост за всё окно. По сути `increase(x[5m]) = rate(x[5m]) * 300`. `rate()` удобна для графиков интенсивности, а `increase()` отвечает на вопрос «сколько событий произошло за последние N минут».

**7. Почему в конфигурации Prometheus приложение указывается как app:8000, а не localhost:8000?**  
Prometheus работает в своём контейнере, и `localhost` для него означает сам этот контейнер, а не компьютер и не контейнер приложения. Приложение доступно в сети Docker Compose по имени сервиса `app`, которое разрешает встроенный DNS Docker.

**8. Почему Grafana должна обращаться к Prometheus по адресу http://prometheus:9090?**  
Запросы к источнику данных отправляет сервер Grafana изнутри своего контейнера, а не браузер пользователя. `localhost:9090` внутри контейнера Grafana никуда не ведёт. Prometheus доступен в общей сети по имени сервиса `prometheus`.

**9. Что означает состояние UP на странице Targets?**  
Последний опрос цели прошёл успешно: Prometheus подключился к эндпоинту, получил ответ HTTP 200 и разобрал метрики. Для каждой цели Prometheus также пишет служебную метрику `up`, равную 1 при успешном опросе и 0 при ошибке (состояние DOWN).

**10. Какие преимущества даёт запуск системы мониторинга с помощью Docker Compose?**  
Весь стенд описан в одном файле и поднимается одной командой `docker compose up -d`. Окружение воспроизводимо благодаря зафиксированным версиям образов, а компоненты изолированы друг от друга. Есть общая сеть с обращением по именам сервисов, тома для хранения данных и порядок запуска через `depends_on`. Стенд легко пересобрать, остановить или удалить, а конфигурацию удобно хранить в Git.

## 11. Вывод

В ходе работы разработано Python-приложение, которое отдаёт четыре пользовательские метрики трёх типов (Counter, Gauge, Histogram). Подготовлен Dockerfile, а в Docker Compose развёрнут стенд из трёх сервисов: app, prometheus и grafana. Prometheus настроен на опрос приложения каждые 5 секунд; цель находится в состоянии UP, метрики доступны через PromQL. В Grafana подключён источник данных Prometheus и создан дашборд «Monitoring Lab» с пятью обязательными панелями и одной дополнительной (средняя продолжительность операции). В самостоятельной части изменён диапазон генерации загрузки, и после пересборки приложения изменение сразу отразилось на дашборде. Работа показала, как устроена pull-модель мониторинга, чем различаются типы метрик и как с помощью `rate()`, `increase()` и `histogram_quantile()` превращать сырые метрики в полезные показатели.

## 12. Завершение работы

```bash
docker compose down        # остановить стенд
docker compose down -v     # остановить и удалить тома с данными
```
