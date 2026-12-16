# Лабораторная работа № 8. Мониторинг ML-сервиса: Prometheus + Grafana

## Краткое описание

В ходе работы поднимаем **FastAPI**-сервис предсказаний (линейная регрессия на данных лабораторной № 2, модель — из лабораторной № 3) и настраиваем для него мониторинг: **Prometheus** собирает метрики с эндпоинта `/metrics`, **Grafana** строит дашборды. Затем симулируем отправку запросов к модели, собираем статистику и изучаем метрики.

```
Тестовые запросы (терминал / ноутбук)
              │
              ▼
ml-api (FastAPI, :8308)   /predict  /health  /metrics
              │
              ▼
Prometheus (:8309)        опрашивает /metrics каждые 30 секунд
              │
              ▼
Grafana (:8310)           дашборды и визуализация
```

## Что нужно до начала работы

- База данных из **лабораторной № 2**  для генерации тестовых запросов `lab_02/data/db/data_lab02_prepared.db`.
- Модель и артефакты из **лабораторной № 3**: `model.joblib`, `scaler.joblib`, `feature_columns.joblib` (линейная регрессия).


> Лабораторная «лёгкая»: три небольших контейнера, GitLab и Airflow для неё не нужны.

## Подготовка

### 1. Копируем артефакты модели

Скопировать артефакты:

```bash
cd ~/labs/lab_08

# Папка результатов из лабораторной № 3 (подставьте свой каталог с датой)
mkdir -p model
cp ../lab_03/results/<дата>/model.joblib model/
cp ../lab_03/results/<дата>/scaler.joblib model/
cp ../lab_03/results/<дата>/feature_columns.joblib model/
ls model/
```

### 2. Запускаем окружение

```bash
cd ~/labs/lab_08/monitoring
docker compose up -d

# Проверяем, что все три контейнера запущены
docker compose ps
```

Поднимаются три сервиса (конфиг — `monitoring/docker-compose.yml`,
с подробными комментариями — `monitoring/description.docker-compose.yaml`):

- **ml-api** — FastAPI-сервис (из `service.py`), порт `8308`;
- **Prometheus** — порт `8309` (внутри контейнера `9090`);
- **Grafana** — порт `8310` (внутри контейнера `3000`), логин `admin`, пароль `admin`.

### 3. Запускаем Jupyter

```bash
cd ~/labs
uv run jupyter notebook
```

