# HomeFinder

HomeFinder — агрегатор актуальных объявлений об аренде квартир. Пользователь получает ленту с фильтрами в Telegram Mini App, сохраняет объявления в избранное и подписывается на уведомления через бота. Сбор объявлений с площадок выполняется отдельным сервисом парсинга и передаётся в HomeFinder через ingest API.

## Статус

Сейчас подготовлен каркас проекта и инфраструктура для локальной разработки. Исходный код API, Mini App, бота и миграции БД ещё предстоит реализовать.

## Стек

- **Backend:** Node.js, TypeScript, Fastify, Zod, Prisma.
- **Хранилище:** PostgreSQL + PostGIS для объявлений и геозапросов; Redis + BullMQ для фоновых задач и уведомлений.
- **Mini App:** React, Vite, `@telegram-apps/sdk`, TanStack Query.
- **Бот:** grammY; на MVP работает как модуль `apps/api` через webhook.
- **Интеграция с парсером:** REST ingest API с пакетной отправкой и идемпотентным upsert.
- **Инфраструктура разработки:** pnpm workspaces, Docker Compose, TypeScript в strict-режиме.

## Структура репозитория

```text
apps/
  api/                 Fastify API, Telegram-бот, ingest, фоновые воркеры
    prisma/            Схема Prisma и миграции (будут добавлены)
    src/
  web/                 React + Vite, Telegram Mini App
    src/
packages/
  shared/              Общие DTO, Zod-схемы и типы для API и Mini App
    src/
docs/
  architecture.md      Архитектура, границы компонентов и ключевые решения
  data-model.md        Предлагаемая модель данных и индексы
  ingest-api.md        Контракт интеграции с сервисом парсинга
  roadmap.md           Этапы реализации MVP
docker-compose.yml     PostgreSQL/PostGIS и Redis для локальной разработки
```

## Локальный запуск инфраструктуры

Требуются Node.js 20+, pnpm и Docker.

```bash
corepack enable
pnpm install
cp .env.example .env
pnpm db:up
```

PostgreSQL будет доступен на `localhost:5432`, Redis — на `localhost:6379`. Реальные токены и ключи хранятся только в локальном `.env`; файл `.env.example` содержит исключительно примеры.

## Основные сценарии MVP

1. Парсер отправляет найденные объявления пачками в `POST /ingest/v1/listings`.
2. API валидирует пакет, выполняет upsert по `(source, external_id)` и обновляет `last_seen_at`.
3. Новые и изменённые объявления проходят отбор по активным подпискам; уведомления отправляются через BullMQ.
4. Пользователь открывает Mini App, проходит авторизацию через Telegram `initData`, смотрит ленту и карточку объявления, фильтрует по цене, комнатам и местоположению.
5. Долго не подтверждённые парсером объявления переводятся в архив и исключаются из основной выдачи.

## Документация

- [Архитектура и границы MVP](docs/architecture.md)
- [Модель данных](docs/data-model.md)
- [Ingest API для парсера](docs/ingest-api.md)
- [План реализации MVP](docs/roadmap.md)
