# DEFENSE — Завдання 5: Архітектура (Component Diagram)

## Намір і критерії (1–2 речення):
Побудувати компонентну модель платформи онлайн-курсів.

## Топ-3 розбіжності + коміт-виправлення:
- `ISubscriptionRepository` не мав операції отримання підписки за парою учень + курс. Були лише `findExpired`, `findByExternalPaymentId`, `updateStatus`, `createSubscription`, `createPayment`. Виправлено в [spec](https://github.com/grmaryna/MathHub/commit/47bb1ab3ce0cab361e5acc32e63721b9987755f9), діаграму змінювати не довелось, бо нових залежностей не зʼявилось.

- файли дз ніде не зберігались, учень передає файл, проте ніяка система його не зберігає. Виправлено в [spec](https://github.com/grmaryna/MathHub/commit/8a7c4c924b2e0a81cffd8e310d2c2f32882f5ab8) та діаграму виправлено в [diagram](https://github.com/grmaryna/MathHub/commit/466bca529a4907a0a33db973d653fb808b560670)

- Subscription Service не може перевірити вік учня, а за вимогами, якщо учню менше 14 років, то має оплачувати опікун. Виправлення в [spec](https://github.com/grmaryna/MathHub/commit/2ebc513c10a07f7c47fef47193bac9ddc4843497) та діаграму змінювати не довелось, оскільки нових залежностей не зʼявилось.

## Ключове рішення — які альтернативи зважив і чому обрав цю (ADR):
**Назва:** доступ до курсів і ДЗ

**Контекст:** доступ до занять і ДЗ залежить від статусу підписки (`active`/`grace`/`closed`/`expired`) і перевіряється в `openCourse`, `submitHomework`, `getSubmissionResults`. Дані заняття належать `Course Service`, ДЗ і здачі - `Homework Service`, правила доступу - `Subscription Service`. Треба було вирішити, хто обробляє ці виклики.

**Рішення:** `Subscription Service` сам виконує `openCourse`, `submitHomework`, `getSubmissionResults` і бере заняття та ДЗ через required-інтерфейси `ICourseCatalog` та `IHomeworkAccess`. `Homework Service` для перевірки доступу до курсу під час роботи з ДЗ читає підписки через `ISubscriptionRepository`, а не через `Subscription Service`. Наслідок: залежності йдуть в один бік (`Backend API` → `Subscription Service` → `Homework Service` → `Data Access`), циклу немає.

**Альтернативи:** 

1. `Homework Service` викликає `Subscription Service` для перевірки доступу. Але разом із залежністю `Subscription Service` → `Homework Service` це дало б цикл.
2. Окремий `Access Service` між ними. Мінус: ще один компонент і ще одна залежність; діаграма розростається.

## Перевірка — узгодженість із попередньою моделлю (як перевірив):
Звірено із вимогами та ER-діагармою