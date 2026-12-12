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

## Інтерфейси (provided / required)
 
| № | Інтерфейс | Надає (provided) | Потребують (required) | Операції | Звідки |
|--|--|--|--|--|--|
| 1 | `IWebApi` | `Backend API` | `Web UI` | HTTP-ендпоінти за ролями: реєстрація і вхід, каталог, кабінети, `openCourse`, `submitHomework`, `getSubmissionResults`, оцінювання, оплата, адмін-операції | REQ-01…07, 40; повідомлення `Student` - система в sequence |
| 2 | `IAccountService` | `Account Service` | `Backend API` | `registerUser`, `confirmEmail`, `authenticate`, `changePassword`, `createStudentByParent`, `inviteTeacher`, `getChildren` | REQ-01…05, 08…10, 47, 48 |
| 3 | `ICourseService` | `Course Service` | `Backend API` | `getCatalog`, `createCourse`, `updateCourse`, `setCourseActive`, `addLesson`, `setRecordingUrl` | REQ-11…13, 15, 40, 44, 45, 49, 50 |
| 4 | `IHomeworkService` | `Homework Service` | `Backend API` | `createHomework`, `getUngradedSubmissions`, `gradeSubmission` | REQ-17, 18, 22, 23 |
| 5 | `IHomeworkAccess` | `Homework Service` | `Subscription Service` | `getHomework(courseId)`, `saveSubmission(studentId, homeworkId, file)`, `findGradedSubmissions(studentId, courseId)` | sequence `submitHomework`, `getSubmissionResults`; REQ-20, 21 |
| 6 | `ISubscriptionAccess` | `Subscription Service` | `Backend API` | `openCourse(courseId)`, `submitHomework(homeworkId, file)`, `getSubmissionResults(courseId)` | sequence REQ-31, REQ-32-closed, REQ-32-history; процес, кроки 12-21 |
| 7 | `ISubscriptionBilling` | `Subscription Service` | `Backend API` | `initiatePayment(courseId, promoCode)`, `cancelSubscription(subscriptionId)`, `createPromoCode`, `deactivatePromoCode` | REQ-25, 28, 29, 33…37, 42, 43 (поза sequence) |
| 8 | `IPaymentCallback` | `Subscription Service` | `Payment Gateway` | `confirmPayment(studentId, courseId, paymentMethod, externalPaymentId, amount)` - `paymentConfirmed(externalPaymentId)` | sequence REQ-46; процес, кроки 6-11; REQ-25, 26, 46 |
| 9 | `IPaymentRequest` | `Payment Gateway` | `Subscription Service` | `requestPayment(amount, studentId, courseId)` - результат (відхилено або таймаут 30 с, платіж `failed`) | REQ-27 (немає в sequence і процесі) |
| 10 | `INotification` | `Notification Service` | `Account Service`, `Homework Service`, `Subscription Service` | `sendEmailConfirmation`, `sendTeacherInvitation`, `sendNewHomework`, `sendGradeResult`, `sendRenewalReminder` | REQ-01, 10, 19, 24, 30, 47 |
| 11 | `IEmailDelivery` | `Email Provider` | `Notification Service` | `sendEmail(to, subject, body)` | REQ-19, 24 |
| 12 | `IUserRepository` | `Data Access` | `Account Service`, `Course Service`, `Homework Service` | створення, пошук, оновлення `Parent`, `Student`, `Teacher` | ER |
| 13 | `ICourseRepository` | `Data Access` | `Course Service` | `Course`, `Lesson` | ER |
| 14 | `IHomeworkRepository` | `Data Access` | `Homework Service` | `Homework`, `Homework_submission` | ER |
| 15 | `ISubscriptionRepository` | `Data Access` | `Subscription Service`, `Homework Service` (читання) | `findExpired(today)`, `updateStatus(subscriptionId, status)`, `createSubscription(...)`, `createPayment(...)`, `findByExternalPaymentId(externalPaymentId)` | sequence, процес |
| 16 | `ISql` | `Database` | `Data Access` | SQL-запити | ER |