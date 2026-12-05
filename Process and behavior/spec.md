# Завдання 4: Процес / поведінка (Activity, BPMN або машина станів)

## [UC-29](/Sequence%20Diagram/UC-29.feature): Закриття доступу до курсу після завершення підписки 

### Ролі
| № | Роль | Що робить? |
|--|--|--|
| 1 | `Student` | відкриває курс, здає дз |
| 2 | `Scheduler` | запускає щоденну перевірку підписок |
| 3 | `SubscriptionService` | змінює статус підписки, створює підписку і платіж, відповідає на запити `Student` і `Payment Gateway` |
| 4 | `Payment Gateway` | повідомляє про успішну оплату (`confirmPayment`) і отримує підтвердження обробки (`paymentConfirmed`); без підтвердження повторює повідомлення |

| № | Роль | Крок | Умова | Повідомлення |
|--|--|--|--|--|
| 1 | `Scheduler` | запускає щоденну перевірку підписок | - | надсилає `runDailyCheck()` до `SubscriptionService` |
| 2 | `SubscriptionService` | знаходить підписки, у яких `end_date` минув і статус `active` або `grace`; для кожної шукає останню підписку цього студента на цей курс | цикл по кожній простроченій підписці; якщо знайдена новіша підписка, то крок 3; якщо ні, то крок 4 | - |
| 3 | `SubscriptionService` | позначає стару підписку `expired`, доступ не закриває | кінець ітерації | - |
| 4 | `SubscriptionService` | перевіряє скільки часу пройшло від `end_date` | якщо від `end_date` минуло не більше 7 діб, то виставляється статус `grace` (якщо підписка вже в `grace`, статус не змінюється), якщо більше 7 діб, то виставляється статус `closed` | - |
| 5 | `SubscriptionService` | завершує перевірку після обробки всіх підписок | після циклу | надсилає `checkCompleted()` до `Scheduler`; без відповіді `Scheduler` нічого не робить, наступний щоденний запуск повторює перевірку (безпечно, бо вибірка `active` або `grace` дає той самий результат) |

| № | Роль | Крок | Умова | Повідомлення |
|--|--|--|--|--|
| 6 | `Payment Gateway` | повідомляє про успішну оплату продовження | може прийти будь-коли; якщо не прийде до кінця 7-ї доби, крок 4 закриє доступ, але й після закриття оплата приймається (рішення 2) | надсилає `confirmPayment(studentId, courseId, paymentMethod, externalPaymentId, amount)` до `SubscriptionService`; відповідь `paymentConfirmed` у кроці 11 |
| 7 | `SubscriptionService` | перевіряє, чи платіж із цим `externalPaymentId` уже оброблено | так: крок 11 (повторно підтвердити, нової підписки не створювати); ні: крок 8 (рішення 5) | - |
| 8 | `SubscriptionService` | знаходить останню підписку студента на цей курс | статус `active`, `grace` або `closed`: крок 9; якщо підписки немає (перша покупка), це поза межами UC-29 і діє REQ-25 | - |
| 9 | `SubscriptionService` | бере умови курсу (`duration`, `price`) і рахує дати: для `grace` і `active` `start_date` = `end_date` попередньої + 1 доба (REQ-46); для `closed` `start_date` = день оплати (рішення 3, REQ-25); `end_date` = `start_date` + `duration` | - | - |
| 10 | `SubscriptionService` | створює нову підписку зі статусом `active`, потім зберігає платіж зі статусом success і сумою `amount`, отриманою від шлюзу, і зв'язує його з підпискою; `price` курсу йде в підписку і не підміняє суму платежу | платіж після підписки, бо йому потрібен `subscriptionId`, тому це послідовні кроки | - |
| 11 | `SubscriptionService` | підтверджує обробку оплати | - | надсилає `paymentConfirmed(externalPaymentId)` до `Payment Gateway`; без відповіді (таймаут) шлюз повторює `confirmPayment`, що безпечно завдяки кроку 7 (рішення 5); у діаграмі це гілка «таймаут» |
 
| № | Роль | Крок | Умова | Повідомлення |
|--|--|--|--|--|
| 12 | `Student` | відкриває курс | - | надсилає `openCourse(courseId)` до `SubscriptionService`; відповідь `returnCourseAccess` у кроці 15 |
| 13 | `SubscriptionService` | читає останню підписку студента на цей курс | статус `active`, `grace` або `closed`, значення потрібне в кроці 14 | - |
| 14 | `SubscriptionService` | **fork**, дві гілки паралельно: (а) збирає заняття і ДЗ: для `closed` лише створені до `end_date`, інакше всі; (б) формує пропозицію: `grace` продовжити підписку, `closed` оформити нову, `active` пропозиції немає (рішення 1) | гілки незалежні, жодна не використовує результат іншої | - |
| 15 | `SubscriptionService` | **join**: збирає відповідь з обох гілок | чекає завершення обох | надсилає `returnCourseAccess(lessons, homework, offer)` до `Student` (`offer` порожній для `active`); без відповіді студент повторює запит, стан не змінюється, бо `openCourse` лише читає (рішення 6) |
 
| № | Роль | Крок | Умова | Повідомлення |
|--|--|--|--|--|
| 16 | `Student` | здає ДЗ | - | надсилає `submitHomework(homeworkId, file)` до `SubscriptionService`; відповідь у кроках 18-19; без відповіді (таймаут) `Student` повторює запит, кожна здача створює окремий запис `Homework_submission`, тому повтор дає дубль, що допустимо |
| 17 | `SubscriptionService` | читає останню підписку і перевіряє статус | `active` або `grace`: крок 18; `closed`: крок 19 | - |
| 18 | `SubscriptionService` | приймає здачу (запис `Homework_submission` створюється за кадром) | - | надсилає «здачу прийнято» до `Student` |
| 19 | `SubscriptionService` | відхиляє здачу | - | надсилає помилку «доступ закрито» до `Student` |

| № | Роль | Крок | Умова | Повідомлення |
|--|--|--|--|--|
| 20 | `Student` | відкриває свої результати | - | надсилає `getSubmissionResults(courseId)` до `SubscriptionService`; відповідь у кроці 21; без відповіді `Student` повторює запит, стан не змінюється, бо запит лише читає |
| 21 | `SubscriptionService` | читає здачі студента за курсом зі статусом `graded`; статус підписки не перевіряє | історія і оцінки доступні за будь-якого статусу підписки (REQ-32) | надсилає `grade` і `feedback` до `Student` |

## Обрана форма

**Форма:** Activity-діаграма (PlantUML)

**Обгрунтування:** діаграма напряму відображає чотири властивості процесу: кількох виконавців із повідомленнями між ними, розгалуження за умовами і паралельні гілки. Машина станів не підійшла, бо описує життєвий цикл одного об'єкта, а в нашому процесі статуси Subscription лише частина логіки: оплата створює нову підписку, а не змінює стан старої, і паралельність `openCourse` до зміни стану не належить. BPMN був би надлишковим, оскільки в процесі лише один внутрішній сервіс і два зовнішні учасники, а складна оркестрація пулів не потрібна, тоді як XML значно громіздкіший без виграшу в точності. Запит `getSubmissionResults` включено окремою гілкою, бо REQ-32 вимагає, щоб історія здач, оцінки й фідбек лишалися доступними за будь-якого статусу підписки. У діаграмі це видно на контрасті з `submitHomework`: за `closed` здачу відхиляють, а результати показують.

## Таблиця поведомлень

| Запит | Відповідь | Без відповіді | У sequence |
|--|--|--|--|
| `runDailyCheck()` (`Scheduler` - `SubscriptionService`) | `checkCompleted()` | `Scheduler` нічого не робить, наступний запуск повторює перевірку; безпечно, бо вибірка `active`/`grace` дає той самий результат | `runDailyCheck()`, `checkCompleted()` |
| `confirmPayment(studentId, courseId, paymentMethod, externalPaymentId, amount)` (`Payment Gateway` - `SubscriptionService`) | `paymentConfirmed(externalPaymentId)` | таймаут: шлюз повторює confirmPayment; дубль не створює підписку (перевірка `externalPaymentId`) | `confirmPayment(studentId, courseId, paymentMethod)`, відповідь «оплату підтверджено» |
| `openCourse(courseId)` (`Student` - `SubscriptionService`) | `returnCourseAccess(lessons, homework, offer)` | таймаут: `Student` повторює запит; стан не змінюється, бо `openCourse` лише читає | `openCourse(courseId)`, `return` без назви |
| `submitHomework(homeworkId, file)` (`Student` → `SubscriptionService`) | «Здачу прийнято» або помилка «Доступ закрито» | таймаут: `Student` повторює запит; кожна здача створює окремий запис `Homework_submission` (REQ-20), тому повтор дає дубль, що допустимо | `submitHomework(homeworkId, file)`, ті самі відповіді |
| `getSubmissionResults(courseId)` (`Student` - `SubscriptionService`) | `grade`, `feedback` | `Student` повторює запит; стан не змінюється, бо запит лише читає | `getSubmissionResults(courseId)`, оцінка і фідбек l|