FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Код сервиса копируется в образ.
# Модель НЕ попадает в образ: она монтируется в контейнер
# как том (см. docker-compose.yaml) — код и данные раздельны.
COPY main.py .

# Порт, на котором слушает uvicorn
EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
