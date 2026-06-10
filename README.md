# Effective Mobile Test Task

Простое веб-приложение (Python HTTP-сервер), работающее за reverse-proxy (Nginx) в Docker-контейнерах.

## Запуск проекта

1. Склонируйте репозиторий.
2. Убедитесь, что порты 80 и 8080 свободны на хосте.
3. Выполните команду запуска в корневой директории:
   ```bash
   docker compose up -d

## Стек технологий

* **Docker & Docker Compose (v2):** Контейнеризация и оркестрация локального окружения.
* **Nginx (1.25-alpine):** Reverse-proxy для маршрутизации трафика и терминирования входящих соединений.
* **Python (3.11-alpine):** Минималистичный backend на базе стандартной библиотеки `http.server`.
* **Linux (Alpine):** Использование легковесных базовых образов для минимизации размера конечных контейнеров и уменьшения attack surface.

## Схема взаимодействия

Логика работы сети:
1. Внешний трафик поступает на хост.
2. Пробрасывается только порт `80` в контейнер Nginx.
3. Nginx проксирует запрос по имени сервиса `backend` во внутреннюю изолированную сеть `effective_net` на порт `8080`.

```mermaid
graph LR
    Client["Client (Browser / cURL)"] -->|":80"| Nginx["Nginx Reverse Proxy (Docker Container)"];
    Nginx -->|":8080"| Backend["Python HTTP Server (Docker Container, non-root)"];
    
    classDef container fill:#2d4263,stroke:#c84b31,stroke-width:2px,color:#fff;
    class Nginx,Backend container;
