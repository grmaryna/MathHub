## Побудова діаграми UML Component Diagram

### Промпт  

Побудуй UML Component Diagram за даним [spec](spec.md)

### Вихід

Згенерував UML Component Diagram за вашим spec: PNG, SVG і вихідний код PlantUML. Діаграма широка, тому деталі зручніше дивитися в SVG.

Як читати:

Кружечок із суцільною лінією означає provided-інтерфейс, а пунктирна стрілка до нього означає required.
IPaymentRequest та IEmailDelivery надають зовнішні системи, тому вони стоять поза межею.
Операції інтерфейсів на діаграму не виносив, вони лишаються в таблиці spec.

Під час побудови помітив три розбіжності, які варто перевірити для аудиту:

ISubscriptionRepository не має пошуку підписки за учнем і курсом. Без нього Subscription Service і Homework Service не зможуть перевірити доступ у openCourse чи під час роботи з ДЗ. Варто додати, наприклад, findByStudentAndCourse(studentId, courseId).
Промокоди ніде не зберігаються. Є createPromoCode і deactivatePromoCode, але жоден репозиторій не має операцій для них. Перевірте, чи є PromoCode в ER-моделі.
REQ-16 і REQ-41 приписані Course Service, але не простежуються до ICourseService. Додайте відповідні операції або поясніть, які з наявних їх покривають.

Можу також виправити ці місця в spec.md і підготувати DEFENSE.md. Для перевірки трасування бажано мати ER-модель, вимоги, sequence і процес.

@startuml component_diagram
title Component Diagram: платформа онлайн-курсів
left to right direction
skinparam componentStyle uml2
skinparam shadowing false
skinparam nodesep 35
skinparam ranksep 90
skinparam defaultFontName DejaVu Sans
skinparam component {
  BackgroundColor #EAF2FB
  BorderColor #33608C
}

actor Guest
actor Student
actor Parent
actor Teacher
actor Admin

rectangle "Межа системи" as SYS {
  component "Web UI" as UI <<UI>>
  component "Backend API" as API <<API>>
  component "Account Service" as ACC <<service>>
  component "Course Service" as CRS <<service>>
  component "Homework Service" as HW <<service>>
  component "Subscription Service" as SUB <<service>>
  component "Notification Service" as NTF <<service>>
  component "Scheduler" as SCH <<service>>
  component "Data Access" as DA <<data access>>
  database "Database" as DB

  interface IWebAccess
  interface IWebApi
  interface IAccountService
  interface ICourseService
  interface ICourseCatalog
  interface IHomeworkService
  interface IHomeworkAccess
  interface ISubscriptionAccess
  interface ISubscriptionBilling
  interface IDailyCheck
  interface IPaymentCallback
  interface INotification
  interface IUserRepository
  interface ICourseRepository
  interface IHomeworkRepository
  interface ISubscriptionRepository
  interface ISql
}

component "Payment Gateway" as PG <<external>> #EEEEEE
component "Email Provider" as EP <<external>> #EEEEEE
interface IPaymentRequest
interface IEmailDelivery

' ===== Актори =====
Guest --> IWebAccess
Student --> IWebAccess
Parent --> IWebAccess
Teacher --> IWebAccess
Admin --> IWebAccess

' ===== Provided (суцільна лінія) =====
IWebAccess - UI
IWebApi -- API
IAccountService -- ACC
ICourseService -- CRS
ICourseCatalog -- CRS
IHomeworkService -- HW
IHomeworkAccess -- HW
ISubscriptionAccess -- SUB
ISubscriptionBilling -- SUB
IDailyCheck -- SUB
IPaymentCallback -- SUB
INotification -- NTF
IUserRepository -- DA
ICourseRepository -- DA
IHomeworkRepository -- DA
ISubscriptionRepository -- DA
ISql -- DB
IPaymentRequest -- PG
IEmailDelivery -- EP

' ===== Required (пунктир) =====
UI ..> IWebApi : use
API ..> IAccountService
API ..> ICourseService
API ..> IHomeworkService
API ..> ISubscriptionAccess
API ..> ISubscriptionBilling
SCH ..> IDailyCheck
PG ..> IPaymentCallback : webhook
SUB ..> IPaymentRequest
SUB ..> ICourseCatalog
SUB ..> IHomeworkAccess
SUB ..> INotification
HW ..> ICourseCatalog
HW ..> INotification
ACC ..> INotification
NTF ..> IEmailDelivery
ACC ..> IUserRepository
CRS ..> IUserRepository
HW ..> IUserRepository
NTF ..> IUserRepository : read
CRS ..> ICourseRepository
HW ..> IHomeworkRepository
HW ..> ISubscriptionRepository : read
SUB ..> ISubscriptionRepository
DA ..> ISql
@enduml

### Коментар

Актори використовують інтерфейс, тож це required, а не суцільна стрілка. Виправлено [комітом](https://github.com/grmaryna/MathHub/commit/c3bfa900b26ad47cd43062486be76f08adce3425).

