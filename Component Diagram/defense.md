# DEFENSE — Завдання 5: Архітектура (Component Diagram)

## Намір і критерії (1–2 речення):


## Топ-3 розбіжності + коміт-виправлення:
- `ISubscriptionRepository` не мав операції отримання підписки за парою учень + курс. Були лише `findExpired`, `findByExternalPaymentId`, `updateStatus`, `createSubscription`, `createPayment`. Виправлено в [spec](https://github.com/grmaryna/MathHub/commit/47bb1ab3ce0cab361e5acc32e63721b9987755f9), діаграму змінювати не довелось, бо нових залежностей не зʼявилось.

- файли дз ніде не зберігались, учень передає файл, проте ніяка система його не зберігає. Виправлено в [spec](https://github.com/grmaryna/MathHub/commit/8a7c4c924b2e0a81cffd8e310d2c2f32882f5ab8) та діаграму виправлено в [diagram](https://github.com/grmaryna/MathHub/commit/466bca529a4907a0a33db973d653fb808b560670)

- Subscription Service не може перевірити вік учня, а за вимогами, якщо учню менше 14 років, то має оплачувати опікун. Виправлення в [spec]() та в [diagram]()

## Ключове рішення — які альтернативи зважив і чому обрав цю (ADR):
**Назва:** 

**Контекст:** 

**Рішення:** 

**Альтернатива:** 

## Нормалізація


## Перевірка — узгодженість із попередньою моделлю (як перевірив):
