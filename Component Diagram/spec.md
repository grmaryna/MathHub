# Завдання 5: Архітектура (Component Diagram)

## Модулі

| № | Шар | Компонент | Що робить | Звідки взявся |
|--|--|--|--|--|
| 1 | UI | `Web UI` | реєстрація і вхід, каталог, кабінети, курс, ДЗ, оплата, адмін-панель | REQ-04, 05, 06, 07, 40; US-01…26 |
| 2 | API | `Backend API` | єдина точка входу для користувачів: сесія, перевірка ролі й видимості даних, перевірка права діяти від імені учня до 14 років через `IAccountService` (рішення 8), маршрутизація до сервісів (виняток: вебхук платіжного шлюзу, див. рішення 5) | REQ-05, 06, 07, 29, 43 |
| 3 | Сервіс | `Account Service` | реєстрація, підтвердження email, вхід, паролі, акаунти учнів до 14 років, запрошення викладача, перевірка права діяти від імені учня за віком (рішення 8) | REQ-01…05, 08…10, 29, 43, 47, 48; ER: `Parent`, `Student`, `Teacher` |
| 4 | Сервіс | `Course Service` | курси, заняття, каталог, записи, редагування, деактивація | REQ-11…13, 15, 16, 40, 41, 44, 45, 49, 50; ER: `Course`, `Lesson` |
| 5 | Сервіс | `Homework Service` | ДЗ, здачі, оцінювання, результати; файли ДЗ і здач зберігає через `File Storage` | REQ-17…24; ER: `Homework`, `Homework_submission` |
| 6 | Сервіс | `Subscription Service` | підписки, правила доступу (`active`/`grace`/`closed`/`expired`), оплата (прийом `confirmPayment`, таймаут 30 с, платежі), промокоди, продовження, скасування | REQ-25…37, 42, 43, 46; ER: `Subscription` (сутностей `Payment` і `PromoCode` в ER немає, див. примітку після таблиці інтерфейсів); `SubscriptionService` із Завдань 3-4 |
| 7 | Сервіс | `Notification Service` | усі листи: підтвердження, запрошення, нове ДЗ, оцінка, нагадування; адреси отримувачів бере з `IUserRepository` (рішення 6) | REQ-01, 10, 19, 24, 30, 47 |
| 8 | Сервіс | `Scheduler` | щоденні задачі: перевірка підписок, нагадування | REQ-30…32 |
| 9 | Data Access | `Data Access` | репозиторії всіх сутностей, єдиний доступ до БД | уся ER-модель |
| 10 | БД | `Database` | реляційна БД | уся ER-модель |
| 11 | Сховище | `File Storage` | зберігає самі файли ДЗ (умови від викладача, здачі учнів), видає `fileUrl`; у БД лишається лише посилання | ER: `Homework.attachment_url`, `Homework_submission.file_url`; REQ-17, 20, 21; sequence `submitHomework` |

## Зовнішні інтеграції

| Система | Що робить | З ким взаємодіє | Звідки |
|--|--|--|--|
| `Payment Gateway` | підтверджує або відхиляє оплату | `Subscription Service`: шлюз повідомляє `confirmPayment`, система надсилає запит на оплату | REQ-25…27, 46 |
| `Email Provider` | доставляє листи | `Notification Service` | REQ-01, 10, 19, 24, 30, 47 |

SMS-провайдер, OAuth/Identity-провайдер і зовнішні API не використовуються: у вимогах їх немає (вхід лише за email і паролем, сповіщення лише листами).

## Свідомі рішення

| № | Рішення | Обґрунтування |
|--|--|--|
| 1 | `Subscription Service` лишається фасадом доступу: `openCourse`, `submitHomework`, `getSubmissionResults` виконує він | заняття, ДЗ і здачі беруться з `Course Service` та `Homework Service` через required-інтерфейси |
| 2 | Окремого `Payment Adapter` немає, шлюз взаємодіє із `Subscription Service` напряму | менше компонентів, відповідність sequence і процесу; ціна: більший сервіс |
| 3 | Один компонент `Data Access` із чотирма інтерфейсами репозиторіїв | діаграма не розростається |
| 4 | `Homework Service` читає підписки через `ISubscriptionRepository`, а не через `Subscription Service` | `Subscription Service` уже залежить від `Homework Service`, зворотна залежність створила б цикл. Читання потрібне для перевірки доступу до курсу під час роботи з ДЗ; ціна: логіка статусів `active`/`grace`/`closed`/`expired` може дублюватися |
| 5 | Вебхук `Payment Gateway` (`confirmPayment`) іде напряму в `Subscription Service`, повз `Backend API` | шлюз не користувач: у нього немає сесії та ролі, тому перевірка ролей `Backend API` до нього не застосовна; запит автентифікується підписом шлюзу. Це єдиний виняток із правила «єдина точка входу» |
| 6 | `Notification Service` читає адреси через `IUserRepository` (лише читання); `INotification` приймає ідентифікатор отримувача | `Subscription Service` не має доступу до даних користувачів, тож адресу не може передати; винятком є `sendTeacherInvitation(email, ...)`: запрошений ще не є користувачем і адреса передається явно. Ціна: ще одна залежність від `Data Access` |
| 7 | Файли ДЗ зберігає окремий внутрішній компонент `File Storage` (`IFileStorage`), а не `Database`; `Homework Service` зберігає файл у ньому і записує отриманий `fileUrl` у `Homework.attachment_url` або `Homework_submission.file_url` через `IHomeworkRepository`; `Subscription Service` файл лише передає далі; `Backend API` віддає файл після перевірки ролі й видимості | ER містить лише посилання, а реляційна БД не призначена для файлів; внутрішній компонент не додає точки перетину межі. Альтернатива: зовнішнє хмарне сховище (було б п'яте перетинання межі). Ціна: ще один компонент |
| 8 | Правило віку (REQ-29, 43: учню до 14 років оплатити курс чи скасувати підписку може лише `Parent`) перевіряє `Backend API` через `Account Service` (`canActForStudent(actorId, studentId)`) перед викликом `ISubscriptionBilling`; `Subscription Service` вік не перевіряє й довіряє `Backend API` | `Account Service` володіє `Parent`/`Student` (`birth_date`, `parent_id`), а перевірка прав і є завданням `Backend API`; нових залежностей немає. Альтернатива: дати `Subscription Service` читання `IUserRepository` (суперечить рішенню 6, нова залежність). Ціна: правило живе в шарі API, тому будь-який новий вхід до `ISubscriptionBilling` повинен його викликати |

## Межа системи

**Всередині:** `Web UI`, `Backend API`, `Account Service`, `Course Service`, `Homework Service`, `Subscription Service`, `Notification Service`, `Scheduler`, `Data Access`, `Database`, `File Storage`.

**Ззовні:** `Payment Gateway`, `Email Provider`; користувачі `Guest`, `Student`, `Parent`, `Teacher`, `Admin` (актори).

### Точки перетину межі

| № | Інтерфейс | Provider | Consumer | Напрямок виклику |
|--|--|--|--|--|
| 1 | `IWebAccess` | `Web UI` | користувачі (`Guest`, `Student`, `Parent`, `Teacher`, `Admin`) | користувачі → `Web UI` |
| 2 | `IPaymentCallback` | `Subscription Service` | `Payment Gateway` | `Payment Gateway` → `Subscription Service` |
| 3 | `IPaymentRequest` | `Payment Gateway` | `Subscription Service` | `Subscription Service` → `Payment Gateway` |
| 4 | `IEmailDelivery` | `Email Provider` | `Notification Service` | `Notification Service` → `Email Provider` |

`Scheduler`, `Data Access`, `Database` і `File Storage` межу не перетинають: вони взаємодіють лише з компонентами всередині системи. Інших точок перетину немає.

## Інтерфейси (provided / required)

| № | Інтерфейс | Надає (provided) | Потребують (required) | Операції | Звідки |
|--|--|--|--|--|--|
| 1 | `IWebApi` | `Backend API` | `Web UI` | HTTP-ендпоінти за ролями: реєстрація і вхід, каталог, кабінети, `openCourse`, `submitHomework`, `getSubmissionResults`, оцінювання, оплата, адмін-операції | REQ-01…07, 40; повідомлення `Student` → система в sequence |
| 2 | `IAccountService` | `Account Service` | `Backend API` | `registerUser`, `confirmEmail`, `authenticate`, `changePassword`, `createStudentByParent`, `inviteTeacher`, `getChildren`, `canActForStudent(actorId, studentId)` (учню до 14 років дозволено лише `Parent`) | REQ-01…05, 08…10, 29, 43, 47, 48; рішення 8 |
| 3 | `ICourseService` | `Course Service` | `Backend API` | `getCatalog`, `createCourse`, `updateCourse`, `setCourseActive`, `addLesson`, `setRecordingUrl` | REQ-11…13, 15, 40, 44, 45, 49, 50 |
| 4 | `ICourseCatalog` | `Course Service` | `Subscription Service`, `Homework Service` | `getCourseTerms(courseId)` → (duration, price), `getLessons(courseId)`, `getLesson(lessonId)` (власник курсу) | sequence REQ-46 (`getCourseTerms`), `openCourse`; REQ-17 |
| 5 | `IHomeworkService` | `Homework Service` | `Backend API` | `createHomework(..., attachment)`, `getUngradedSubmissions`, `gradeSubmission` | REQ-17, 18, 22, 23 |
| 6 | `IHomeworkAccess` | `Homework Service` | `Subscription Service` | `getHomework(courseId)`, `saveSubmission(studentId, homeworkId, file)`, `findGradedSubmissions(studentId, courseId)` | sequence `submitHomework`, `getSubmissionResults`; REQ-20, 21 |
| 7 | `ISubscriptionAccess` | `Subscription Service` | `Backend API` | `openCourse(courseId)`, `submitHomework(homeworkId, file)`, `getSubmissionResults(courseId)` | sequence REQ-31, REQ-32-closed, REQ-32-history; процес, кроки 12-21 |
| 8 | `ISubscriptionBilling` | `Subscription Service` | `Backend API` | `initiatePayment(studentId, courseId, promoCode)`, `cancelSubscription(subscriptionId)`, `createPromoCode`, `deactivatePromoCode` | REQ-25, 28, 29, 33…37, 42, 43 (поза sequence); право ініціювати перевіряє `Backend API`, рішення 8 |
| 9 | `IDailyCheck` | `Subscription Service` | `Scheduler` | `runDailyCheck()` → `checkCompleted()`; `sendRenewalReminders()` (поза sequence) | sequence, процес, кроки 1-5; REQ-30 |
| 10 | `IPaymentCallback` | `Subscription Service` | `Payment Gateway` | `confirmPayment(studentId, courseId, paymentMethod, externalPaymentId, amount)` → `paymentConfirmed(externalPaymentId)` | sequence REQ-46; процес, кроки 6-11; REQ-25, 26, 46 |
| 11 | `IPaymentRequest` | `Payment Gateway` | `Subscription Service` | `requestPayment(amount, studentId, courseId)` → результат (відхилено або таймаут 30 с, платіж `failed`) | REQ-27 (немає в sequence і процесі) |
| 12 | `INotification` | `Notification Service` | `Account Service`, `Homework Service`, `Subscription Service` | `sendEmailConfirmation(userId)`, `sendTeacherInvitation(email, ...)`, `sendNewHomework(studentId, ...)`, `sendGradeResult(studentId, ...)`, `sendRenewalReminder(studentId, ...)` | REQ-01, 10, 19, 24, 30, 47; рішення 6 |
| 13 | `IEmailDelivery` | `Email Provider` | `Notification Service` | `sendEmail(to, subject, body)` | REQ-01, 10, 19, 24, 30, 47 |
| 14 | `IUserRepository` | `Data Access` | `Account Service`, `Course Service`, `Homework Service`, `Notification Service` (читання) | створення, пошук, оновлення `Parent`, `Student`, `Teacher` | ER; рішення 6 |
| 15 | `ICourseRepository` | `Data Access` | `Course Service` | `Course`, `Lesson` | ER |
| 16 | `IHomeworkRepository` | `Data Access` | `Homework Service` | `Homework`, `Homework_submission` | ER |
| 17 | `ISubscriptionRepository` | `Data Access` | `Subscription Service`, `Homework Service` (читання) | `findExpired(today)`, `findByStudentAndCourse(studentId, courseId)`, `updateStatus(subscriptionId, status)`, `createSubscription(...)`, `createPayment(...)`, `findByExternalPaymentId(externalPaymentId)`, `createPromoCode(...)`, `findPromoCode(code)`, `deactivatePromoCode(code)` | sequence REQ-31, REQ-32-closed (`openCourse`, `submitHomework`), процес; REQ-33…37; рішення 4 |
| 18 | `ISql` | `Database` | `Data Access` | SQL-запити | ER |
| 19 | `IWebAccess` | `Web UI` | користувачі (`Guest`, `Student`, `Parent`, `Teacher`, `Admin`) | дії в браузері: форми, перегляд каталогу, кабінети | REQ-04…07, 40; US-01…26 |
| 20 | `IFileStorage` | `File Storage` | `Homework Service`, `Backend API` | `saveFile(file)` → `fileUrl`, `getFile(fileUrl)` | ER: `Homework.attachment_url`, `Homework_submission.file_url`; sequence `submitHomework`; REQ-17, 20, 21; рішення 7 |

### Примітка: розбіжності з ER-моделлю

ER-модель лишена без змін (8 сутностей: `Parent`, `Student`, `Teacher`, `Course`, `Lesson`, `Homework`, `Homework_submission`, `Subscription`). Операції інтерфейсу 17 описують те, що потрібно за вимогами, тому частина з них не має відповідного сховища в ER. Ці розбіжності зафіксовано в аудиті як відкриті:

| Операція / елемент spec | Чого бракує в ER |
|--|--|
| `createPayment(...)`, `findByExternalPaymentId(...)`, платіж `failed` (REQ-27) | сутності `Payment` (в ER лише `payment_method` і `price` у `Subscription`) |
| `updateStatus(subscriptionId, status)`, правила `active`/`grace`/`closed`/`expired` | поля `Subscription.status` |
| `getCourseTerms(courseId)` → (duration, price) | поля тривалості в `Course` |
| `createPromoCode`, `findPromoCode`, `deactivatePromoCode`, `initiatePayment(..., promoCode)` (REQ-33…37) | сутності `PromoCode` і посилання на неї |
| `confirmEmail`, `inviteTeacher` | полів чи сутності для токенів підтвердження і запрошення |

## Залежності

| № | Від | До | Через інтерфейс | Звідки |
|--|--|--|--|--|
| 1 | `Web UI` | `Backend API` | `IWebApi` | REQ-05, 06, 07 |
| 2 | `Backend API` | `Account Service` | `IAccountService` | REQ-01…05, 08…10, 29, 43; рішення 8 |
| 3 | `Backend API` | `Course Service` | `ICourseService` | REQ-11…13, 15, 40 |
| 4 | `Backend API` | `Homework Service` | `IHomeworkService` | REQ-17…23 |
| 5 | `Backend API` | `Subscription Service` | `ISubscriptionAccess`, `ISubscriptionBilling` | sequence, REQ-25…37 |
| 6 | `Scheduler` | `Subscription Service` | `IDailyCheck` | sequence, процес, REQ-30…32 |
| 7 | `Payment Gateway` | `Subscription Service` | `IPaymentCallback` | sequence REQ-46, процес; рішення 5 |
| 8 | `Subscription Service` | `Payment Gateway` | `IPaymentRequest` | REQ-27 |
| 9 | `Subscription Service` | `Course Service` | `ICourseCatalog` | sequence REQ-46 (`getCourseTerms`), `openCourse` |
| 10 | `Subscription Service` | `Homework Service` | `IHomeworkAccess` | sequence `submitHomework`, `getSubmissionResults` |
| 11 | `Subscription Service` | `Notification Service` | `INotification` | REQ-30 |
| 12 | `Homework Service` | `Course Service` | `ICourseCatalog` | REQ-17 |
| 13 | `Homework Service` | `Notification Service` | `INotification` | REQ-19, 24 |
| 14 | `Account Service` | `Notification Service` | `INotification` | REQ-01, 10, 47 |
| 15 | `Notification Service` | `Email Provider` | `IEmailDelivery` | REQ-01, 10, 19, 24, 30, 47 |
| 16 | `Account Service`, `Course Service`, `Homework Service`, `Notification Service` (читання) | `Data Access` | `IUserRepository` | ER; рішення 6 |
| 17 | `Course Service` | `Data Access` | `ICourseRepository` | ER |
| 18 | `Homework Service` | `Data Access` | `IHomeworkRepository`, `ISubscriptionRepository` (читання) | ER; рішення 4 |
| 19 | `Subscription Service` | `Data Access` | `ISubscriptionRepository` | sequence, процес |
| 20 | `Data Access` | `Database` | `ISql` | ER |
| 21 | `Homework Service` | `File Storage` | `IFileStorage` | `saveFile` у `createHomework`, `saveSubmission`; REQ-17, 20; рішення 7 |
| 22 | `Backend API` | `File Storage` | `IFileStorage` | `getFile`: перегляд файлів ДЗ і здач; REQ-18, 21, 22; рішення 7 |