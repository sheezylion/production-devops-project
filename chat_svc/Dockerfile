FROM python:3.9-slim

# Install system dependencies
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

# Fix header issue (optional, keep if needed)
RUN ln -s /usr/include/locale.h /usr/include/xlocale.h || true

ENV PYTHONUNBUFFERED=1
ENV APP_HOME=/microservice/

WORKDIR $APP_HOME

# Install dependencies
COPY requirement*.txt ./
RUN pip install --upgrade pip && \
    pip install -r requirements-docker.txt

# Copy app
COPY . .

EXPOSE 8080

CMD ["python", "manage.py"]