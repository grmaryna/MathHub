# Завдання 5: Архітектура (Component Diagram)

## Модулі

| № | Шар | Компонент | Що робить | Звідки взявся |
|--|--|--|--|--|
| 1 | UI | `Web UI` | реєстрація і вхід, каталог, кабінети, курс, ДЗ, оплата, адмін-панель | REQ-04, 05, 06, 07, 40; US-01…26 |
| 2 | API | `Backend API` | єдина точка входу: сесія, перевірка ролі й видимості даних, маршрутизація до сервісів | REQ-05, 06, 07 |
| 3 | Сервіс | `Account Service` | реєстрація, підтвердження email, вхід, паролі, акаунти учнів до 14 років, запрошення викладача | REQ-01…05, 08…10, 47, 48; ER: `Parent`, `Student`, `Teacher` |
| 4 | Сервіс | `Course Service` | курси, заняття, каталог, записи, редагування, деактивація | REQ-11…13, 15, 16, 40, 41, 44, 45, 49, 50; ER: `Course`, `Lesson` |
| 5 | Сервіс | `Homework Service` | ДЗ, здачі, оцінювання, результати | REQ-17…24; ER: `Homework`, `Homework_submission` |
| 6 | Сервіс | `Subscription Service` | підписки, правила доступу (`active`/`grace`/`closed`/`expired`), оплата (прийом `confirmPayment`, таймаут 30 с, платежі), промокоди, продовження, скасування | REQ-25…37, 42, 43, 46; ER: `Subscription`, `Payment`; `SubscriptionService` із Завдань 3-4 |
| 7 | Сервіс | `Notification Service` | усі листи: підтвердження, запрошення, нове ДЗ, оцінка, нагадування | REQ-01, 10, 19, 24, 30, 47 |
| 8 | Сервіс | `Scheduler` | щоденні задачі: перевірка підписок, нагадування | REQ-30…32 |
| 9 | Data Access | `Data Access` | репозиторії всіх сутностей, єдиний доступ до БД | уся ER-модель |
| 10 | БД | `Database` | реляційна БД | уся ER-модель |

## Зовнішні інтеграції
 
| Система | Що робить | З ким взаємодіє | Звідки |
|--|--|--|--|
| `Payment Gateway` | підтверджує або відхиляє оплату | `Subscription Service`: шлюз повідомляє `confirmPayment`, система надсилає запит на оплату | REQ-25…27, 46 |
| `Email Provider` | доставляє листи | `Notification Service` | REQ-01, 10, 19, 24, 30, 47 |

## Межа системи
 
**Всередині:** `Web UI`, `Backend API`, `Account Service`, `Course Service`, `Homework Service`, `Subscription Service`, `Notification Service`, `Scheduler`, `Data Access`, `Database`.
 
**Ззовні:** `Payment Gateway`, `Email Provider`; користувачі `Guest`, `Student`, `Parent`, `Teacher`, `Admin` (актори).
 
### Точки перетину межі
 
| № | Інтерфейс | Provider | Consumer | Напрямок виклику |
|--|--|--|--|--|
| 1 | `IWebAccess` | `Web UI` | користувачі (`Guest`, `Student`, `Parent`, `Teacher`, `Admin`) | користувачі → `Web UI` |
| 2 | `IPaymentCallback` | `Subscription Service` | `Payment Gateway` | `Payment Gateway` → `Subscription Service` |
| 3 | `IPaymentRequest` | `Payment Gateway` | `Subscription Service` | `Subscription Service` → `Payment Gateway` |
| 4 | `IEmailDelivery` | `Email Provider` | `Notification Service` | `Notification Service` → `Email Provider` |
 
`Scheduler`, `Data Access` і `Database` межу не перетинають: вони взаємодіють лише з компонентами всередині системи.