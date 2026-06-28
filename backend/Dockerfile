FROM python:3.12

WORKDIR /app

COPY . .

RUN pip install --upgrade pip && pip install fastapi uvicorn sqlalchemy pydantic

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]