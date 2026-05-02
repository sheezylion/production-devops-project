FROM python:3.9-slim

RUN apt-get update && apt-get install -y \
    curl \
    gcc \
    g++ \
    git \
    libffi-dev \
    libssl-dev \
    python3-dev \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

ENV PYTHONUNBUFFERED=1
ENV APP_HOME=/microservice/

WORKDIR $APP_HOME

COPY requirement*.txt ./

RUN pip install --upgrade pip && \
    pip install -r requirements-docker.txt

COPY . .

EXPOSE 5000
CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:8080", "manage:app"]