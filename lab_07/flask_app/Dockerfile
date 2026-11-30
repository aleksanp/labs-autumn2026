FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Код сервиса копируется в образ.
# Модель НЕ попадает в образ: она монтируется в контейнер
# как том (см. docker-compose.yaml) — код и данные раздельны.
COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
