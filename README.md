<div align="center">
  <h1 align="center">khmtdnv</h1>
  <p><strong>Python Backend Developer</strong></p>
</div>
<div align="center">
  <img src="https://img.shields.io/badge/Python-000000?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-000000?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Django-000000?style=flat-square&logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLAlchemy-000000?style=flat-square" />
  <img src="https://img.shields.io/badge/PostgreSQL-000000?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-000000?style=flat-square&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/RabbitMQ-000000?style=flat-square&logo=rabbitmq&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-000000?style=flat-square&logo=docker&logoColor=white" />
</div>

<br>

### 🏗 Проекты

#### [RestaurantFlow](https://github.com/khmtdnv/RestaurantFlow)
*Microservice Management System (Auth, Menu, Order, Payment)*
* **Architecture:** Строгое разделение слоев — presentation-слой полностью изолирован, вся бизнес-логика инкапсулирована на уровне Use Cases.
* **Async Processing:** Написаны кастомные неблокирующие RabbitMQ-консьюмеры, исключающие просадки Event Loop (отказ от блокирующего `await asyncio.Future()`).
* **Data Layer:** Глубокая оптимизация запросов через `SQLAlchemy 2.0`, использование `selectinload` как стандарта для высокопроизводительной асинхронной загрузки связей.
* **Reliability:** Гарантированная консистентность данных между микросервисами за счет CQRS, паттерна Outbox и транзакционной идемпотентности.

#### [TaskManager](https://github.com/khmtdnv/TaskManager)
*Agile Project Management REST API*
* **Background Tasks:** Интеграция связки Celery + Redis для асинхронного выполнения ресурсоемких операций и разгрузки основного API.
* **Observability:** Развернута полноценная система мониторинга на базе Prometheus и Grafana для сбора метрик контейнеров и нод в реальном времени.
* **Infrastructure:** Полная изоляция сервисов и воспроизводимость среды разработки через Docker Compose.

#### [ClothingStore](https://github.com/khmtdnv/ClothingStore)
*E-commerce Platform & Recommendation Engine*
* **Payments & Workflows:** Интеграция Stripe API для проведения транзакций с безопасной обработкой асинхронных вебхуков изменения статуса заказа.
* **Algorithms:** Проектирование in-memory движка товарных рекомендаций (cross-sell/up-sell) средствами Redis.
* **Business Logic:** Автоматическая генерация PDF-документов, реализация мультиязычности (i18n) и фоновая маршрутизация email-уведомлений.

<br>

### 📬 Контакты

<p align="center">
  <a href="https://t.me/khmtdnv"><code>Telegram</code></a> •
  <a href="mailto:khmtdnv@proton.me"><code>Email</code></a>
</p>
