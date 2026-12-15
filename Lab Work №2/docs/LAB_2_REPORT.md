# Лабораторная работа №2. C4 model для проектирования архитектуры программной системы

## Титульный блок

| Поле | Значение |
|---|---|
| **Студент** | Плешка Сергей Андреевич |
| **Группа** | РИС-23-1 |
| **Вариант** | Индивидуальная тема ВКР — платформа для совместного управления домашним хозяйством |
| **Ссылка на ЛР №1** | [LAB_1_REPORT.md](https://github.com/sergplesh/HomeSync/blob/lab-2/Lab%20Work%20№1/docs/LAB_1_REPORT.md) |
| **Репозиторий** | https://github.com/sergplesh/HomeSync |
| **Инструмент диаграмм** | C4-PlantUML |

**Тема:** Использование нотации C4 model для проектирования архитектуры программной системы.

**Цель:** Получить опыт использования графической нотации для фиксации архитектурных решений.

---

## Краткое описание системы

HomeSync — мобильная платформа для семей и других групп людей, совместно проживающих в одном домохозяйстве. Система предоставляет возможности для общения, распределения бытовых задач, планирования дел, ведения общих списков покупок и учёта расходов. Подробное описание требований представлено в [лабораторной работе №1](https://github.com/sergplesh/HomeSync/blob/lab-2/Lab%20Work%20№1/docs/LAB_1_REPORT.md).

**Ключевые NFR из ЛР №1, влияющие на архитектуру:** NFR-01 (производительность), NFR-02 (масштабируемость), NFR-03 (безопасность).

---

## Оглавление

1. [Диаграмма системного контекста](#1-диаграмма-системного-контекста)
2. [Диаграмма контейнеров](#2-диаграмма-контейнеров)
3. [Диаграмма компонентов](#3-диаграмма-компонентов)
4. [Компоненты второго контейнера](#4-компоненты-второго-контейнера)

---

## 1. Диаграмма системного контекста

Диаграмма системного контекста показывает HomeSync как единую программную систему, её основных пользователей и внешнюю систему Firebase Cloud Messaging, которая обеспечивает доставку push-уведомлений.

### Диаграмма

![System Context](../src/01-context.png)

### Описание элементов

| Элемент | Тип | Назначение |
|---|---|---|
| Участник домохозяйства | Person | Использует основные функции HomeSync: общается в семейном чате, управляет бытовыми задачами, календарём, покупками и расходами |
| Владелец домохозяйства | Person | Создаёт домохозяйство, приглашает участников и использует остальные функции системы |
| HomeSync | System | Мобильная платформа для совместного управления домашним хозяйством |
| Firebase Cloud Messaging | System (External) | Внешний сервис, обеспечивающий доставку push-уведомлений пользователям |

### Внешние интеграции

| Внешняя система | Протокол | Назначение |
|---|---|---|
| Firebase Cloud Messaging | HTTPS / REST API | Передача уведомлений из HomeSync во внешний сервис для последующей доставки на устройства пользователей |

FCM выступает посредником между HomeSync и устройствами. Backend-компонент HomeSync отправляет запрос в FCM по HTTPS, передавая registration token устройства и payload уведомления. Далее FCM маршрутизирует сообщение через платформенный транспортный уровень: для Android — Android Transport Layer (ATL), для iOS — Apple Push Notification service (APNs). ATL и APNs управляют постоянными соединениями с устройствами и обеспечивают фактическую доставку push-уведомления.

---

## 2. Диаграмма контейнеров

Диаграмма контейнеров раскрывает внутреннюю архитектуру HomeSync и показывает пять основных контейнеров: мобильное приложение, Backend API, Notification Worker, базу данных и брокер сообщений. Мобильное приложение взаимодействует с Backend API по REST, API работает с базой данных и публикует события в RabbitMQ, а Notification Worker получает эти события и отправляет push-уведомления через Firebase Cloud Messaging.

### Диаграмма

![Containers](../src/02-containers.png)

### Описание контейнеров

| Контейнер | Тип | Технология | Назначение | Какие FR покрывает |
|---|---|---|---|---|
| Mobile App | Container (Mobile Application) | Flutter / Dart | Мобильный интерфейс для Android и iOS. Получает FCM registration token при регистрации в FCM SDK и передаёт его на Backend API для сохранения | FR-01–FR-13, FR-15 |
| Backend API | Container (Application / API) | Java 21 / Spring Boot | Обработка REST-запросов, выполнение бизнес-логики, взаимодействие с хранилищем данных и сохранение registration tokens устройств | FR-01–FR-13 |
| Notification Worker | Container (Background Worker) | Java 21 / Spring Boot | Отдельно развёртываемый сервис. Слушает очередь RabbitMQ и отправляет push-уведомления через FCM | FR-15 |
| HomeSync DB | Database | PostgreSQL 16 | Хранение данных пользователей, домохозяйств, задач, сообщений, календаря, покупок, расходов, а также registration tokens устройств и журнала уведомлений со статусами | — |
| Message Broker | Container (Message Broker) | RabbitMQ 4.2 | Асинхронная передача событий от Backend API к Notification Worker по протоколу AMQP | — |

### Выбор архитектурного стиля — сравнение

Для HomeSync выбран клиент-серверный архитектурный стиль с отдельным фоновым обработчиком Notification Worker и асинхронным обменом сообщениями через RabbitMQ. Полноценная микросервисная архитектура с отдельным сервисом для каждой бизнес-функции не выбрана, поскольку она увеличила бы сложность разработки и сопровождения системы. Вариант единого монолита с синхронной отправкой уведомлений также не выбран: временная недоступность внешнего сервиса уведомлений могла бы замедлять обработку пользовательских запросов. Выделение фонового обработчика позволяет независимо выполнять отправку уведомлений, что способствует поддержанию производительности (NFR-01) и доступности основных функций при сбоях внешнего сервиса (NFR-04), а разделение API и фоновой обработки создаёт возможности для масштабирования отдельных частей системы (NFR-02).

Notification Worker реализован как отдельный процесс Spring Boot, в котором компонент с аннотацией `@RabbitListener` подписан на очередь RabbitMQ. Spring AMQP устанавливает AMQP-соединение с брокером, и RabbitMQ доставляет сообщения consumer-у по мере их поступления — это не polling, а push-модель на уровне протокола. Backend API и Notification Worker не общаются напрямую: API публикует событие в exchange RabbitMQ через `RabbitTemplate`, а Worker забирает его из очереди. Протокол AMQP обеспечивает асинхронную развязку: API не ждёт ответа от Worker и не зависит от доступности FCM в момент пользовательского запроса.

---

## 3. Диаграмма компонентов

Для детализации выбран контейнер Backend API, поскольку он содержит основную бизнес-логику HomeSync и отвечает за обработку запросов мобильного приложения, управление данными и публикацию событий для отправки уведомлений.

### Диаграмма

![Components API](../src/03-components-api.png)

### Описание компонентов

| Компонент | Роль | Технология | Покрываемые FR |
|---|---|---|---|
| API Controllers | Controller | Spring Web MVC | FR-01–FR-13 |
| AuthService | Application Service | Spring Boot / Java 21 | FR-01, FR-02 |
| HouseholdService | Application Service | Spring Boot / Java 21 | FR-03, FR-04 |
| TaskService | Application Service | Spring Boot / Java 21 | FR-06–FR-10 |
| ChatService | Application Service | Spring Boot / Java 21 | FR-05 |
| CalendarService | Application Service | Spring Boot / Java 21 | FR-11 |
| ShoppingService | Application Service | Spring Boot / Java 21 | FR-12 |
| ExpenseService | Application Service | Spring Boot / Java 21 | FR-13 |
| Domain Model | Domain Model | Java 21 | FR-01–FR-13 |
| Repositories | Repository | Spring Data JPA | FR-01–FR-13 |
| NotificationEventPublisher | Integration / Event Publisher | Spring AMQP | FR-15 |

---

## 4. Компоненты второго контейнера

Для дополнительной детализации выбран контейнер Notification Worker. Он отвечает за обработку событий, поступающих от Backend API, подготовку уведомлений и взаимодействие с внешним сервисом Firebase Cloud Messaging.

### Диаграмма

![Components Worker](../src/04-components-worker.png)

### Описание компонентов

| Компонент | Роль | Технология | Покрываемые FR |
|---|---|---|---|
| NotificationEventListener | Message Listener | Spring AMQP (`@RabbitListener`) | FR-15 |
| NotificationDispatcher | Application Service | Spring Boot / Java 21 | FR-15 |
| NotificationTemplateService | Service | Java 21 | FR-15 |
| NotificationRepository | Repository | Spring Data JPA | FR-15 |
| RetryHandler | Retry Handler | Spring Retry | FR-15 |
| FCMClient | Integration / External Client | Java HTTP Client / Firebase Admin SDK | FR-15 |
