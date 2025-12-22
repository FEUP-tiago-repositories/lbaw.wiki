# PA: Product and Presentation

The SportsHub system is being developed as a web-based platform that connects people who want flexible sports options with sports facilities and service providers. It bridges the gap between users who want flexibility and businesses that want to optimize their underused spaces or promote their services in a wider market.

## A9: Product

The SportsHub platform is the result of a carefully designed information system, developed throughout stages A1 to A9. It is a web-based application built using PHP for dynamic web page generation, JavaScript to improve user interaction, and HTML/CSS for structure and presentation, with SQLite used as the backend database.

SportsHub's main goal is to bridge the gap between customers who value accessibility and availability and business owners that want to promote their spaces efficiently.

SportsHub is more than just a sports directory. It allows guests and registered customers to easily browse and book available sports activities, facilities, and services. Additionally, the platform provides filtering and search functionalities, while registered users can manage their profiles and leave reviews. The business owners may also add or edit their spaces.


### 1. Installation

> Link to the release with the final version of the source code in the group's Git repository.\
> Include the full Docker command to start the image available at the group's GitLab Container Registry using the production database.

### 2. Usage

#### 2.1. Administration Credentials

## 2.1. Administration Credentials

| Type  | Email                  | Password  |
|-------|------------------------|-----------|
| Admin | admin1@example.com     | admin123  |

**Administration URL:** http://127.0.0.1:8000/admin/login

## 2.2. User Credentials

| Type           | Email                              | Password     |
|----------------|-----------------------------------|--------------|
| Customer       | nibh.quisque.nonummy@hotmail.edu  | NXV25EBT2MC  |
| Business Owner | dolor.nulla@protonmail.couk       | PDF81OMZ4CZ  |
| Banned user    | dolor.nulla@protonmail.couk       | PDF81OMZ4CZ  |

## 2.3. Mail Trap, Email, Facebook and Google Credentials

| Platform | Email                          | Password        |
|----------|--------------------------------|-----------------|
| MailTrap | sportshub1@proton.me          | Sportshub#2025  |
| Email    | sportshub1@proton.me          | Sportshub#2025  |
| Google   | lbaw25122@tiagoanoliveira.pt  | sportshub       |
| Facebook | lbaw25122@tiagoanoliveira.pt  | sportshub       |

**Email login (for MailTrap identity confirmation):** https://account.proton.me/mail
### 3. Application Help

> Describe where help has been implemented, pointing to working examples.

### 4. Input Validation

> Describe how input data was validated, and provide examples to scenarios using both client-side and server-side validation.

### 5. Check Accessibility and Usability

> Provide the results of accessibility and usability tests using the following checklists. Include the results as PDF files in the group's repository. Add individual links to those files here.
>
> Accessibility: https://ux.sapo.pt/checklists/acessibilidade/\
> Usability: https://ux.sapo.pt/checklists/usabilidade/

### 6. HTML & CSS Validation

> Provide HTML and CSS validation results for the central page of your product (e.g., auction page, event page, product page). Use the following tools and upload the reports as PDFs to the group’s repository and link them here.
>
> HTML: https://validator.w3.org/nu/\
> CSS: https://jigsaw.w3.org/css-validator/

### 7. Revisions to the Project

> List significant revisions made since the initial project specification, highlighting key improvements and fixes.

### 8. Implementation Details

#### 8.1. Libraries Used

| Library / Framework | Description of usage | Example Usage |
|---------------------|---------------------|---------------|
| Illuminate\Support\Facades\DB | Database query builder and raw SQL execution, for example, accesses the password_reset table to insert a new token and to find the line of the user table that matches the given email | [RecoverController.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Http/Controllers/Auth/RecoverController.php) |
| Illuminate\Support\Facades\Hash | Secures password hashing on registration | [RegisterController.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Http/Controllers/Auth/RegisterController.php) |
| Illuminate\Support\Facades\Log | Application logging and debugging, to find errors that may happen while creating a booking | [BookingController.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Http/Controllers/BookingController.php)  |
| Illuminate\Support\Facades\Auth | Handles User authentication and session, used for example on the usercontroller where we log the user in when they create an account or log them out when they delete their account | [UserController.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Http/Controllers/UserController.php) |
| Illuminate\Support\Facades\Gate | Controls authorizations and permissions. Authorization gate facade - used to check if the authenticated user is allowed to respond to a specific review | [ResponseController.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Http/Controllers/BookingController.php) |
| Illuminate\Support\Facades\Validator | Input validation system. Used on schedule controller to validate if the camps were filled in correctly | [ScheduleController.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Http/Controllers/ScheduleController.php) |
| Illuminate\Support\Str | String helper utilities, for example, used on the controller to recover a user's password to generate a random token to use on the link to recover it | [RecoverController.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Http/Controllers/Auth/RecoverController.php) |
| Illuminate\Http\Request | Represents HTTP requests and provides methods to access input data, headers, and files. Used on most controllers, like the space controller, to request and use data given by the http, like the profile picture | [SpaceController.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Http/Controllers/SpaceController.php) |
| Illuminate\Broadcasting\InteractsWithSockets | Trait used on NotificationSent.php that provides socket interaction functionality for broadcasting events, allowing the event to interact with websocket connections | [NotificationSent.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Events/NotificationSent.php) |
| Illuminate\Broadcasting\PrivateChannel | Creates a private broadcasting channel that requires authentication - used in broadcastOn() in NotificationSent.php to create a user-specific private channel | [NotificationSent.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Events/NotificationSent.php) |
| Illuminate\Contracts\Broadcasting\ShouldBroadcast | Interface used in NotificationSent.php that marks this event as broadcastable via Laravel Echo/Pusher/etc., enabling real-time notifications to be pushed to connected clients | [NotificationSent.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Events/NotificationSent.php) |
| Illuminate\Foundation\Events\Dispatchable | Trait that allows the event to be dispatched using event() helper or NotificationSent::dispatch() method | [NotificationSent.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Events/NotificationSent.php) |
| Illuminate\Foundation\Auth\Access\AuthorizesRequests | Trait that provides the authorize() method used to check if the authenticated user can create a Response - automatically throws a 403 exception if the user lacks permission according to the ResponsePolicy | [ResponseController.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Http/Controllers/ResponseController.php) |
| Illuminate\Foundation\Auth\User | Base authentication model. Used on user model to acknowledge it as being able to authenticate himself to log in. | [User.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Http/Models/User.php) |
| Illuminate\Queue\SerializesModels | Trait used on NotificationSent.php that gracefully serializes Eloquent models when the event is queued, storing only the model ID and reloading it when the job processes | [NotificationSent.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Events/NotificationSent.php)  |
| Illuminate\Database\Eloquent\Model | Database interaction via models. Used on all models, for example, User.php | [User.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Models/User.php) |
| Illuminate\Database\Eloquent\Relations\BelongsTo | Database relationship definitions. Used on schedule controller to describe the relationship between a schedule and a space. (schedule belongs to a space) | [Schedule.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Models/Schedule.php) |
| Illuminate\Database\Eloquent\Factories\HasFactory | Model factories for testing/seeding. Used on New reservation notification model to give it the ability to use model factories for creating test data | [NewReservationNotification.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Models/NewReservationNotification.php)|
| Illuminate\Database\Eloquent\Relations\HasMany | Database relationship definitions. Used on schedule controller to describe the relationship between a schedule and a booking. (booking has many schedules) | [Schedule.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Models/NewReservationNotification.php) |
| Illuminate\Notifications\Notifiable | User notification support. Used on the user model to mark user as someone who can receive notifications | [User.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Models/User.php) |
| Carbon\Carbon | Date and time manipulation library. Useful on the schedule controller, where we need to generate and determine time slots | [ScheduleController.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Http/Controllers/ScheduleController.php)|
| Symfony\Component\HttpFoundation\Response | Response is the return type declaration that ensures the admin middleware always returns a valid HTTP response object, whether it's a redirect or passing through to the next request handler. | [CheckAdmin.php](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/app/Http/Middleware/CheckAdmin.php) |

#### 8.2 User Stories

> This subsection should include all high and medium priority user stories, sorted by order of implementation. Implementation should be sequential according to the order identified below.
>
> If there are new user stories, also include them in this table. The owner of the user story should have the name in **bold**. This table should be updated when a user story is completed and another one started.

| US Identifier | Name | Module | Priority | Team Members | State |
|---------------|------|--------|----------|--------------|-------|
| US100 | Sign-in | M02 | High | **Francisco** | 100% |
| US101 | Sign-up | M02 | High | **Francisco** | 100% |
| US102 | Recover Password | M02 | Medium | **Francisco** | 100% |
| US200 | See Home page | M01 | High | **Tiago Oliveira** | 100% |
| US201 | See About page | M01 | Medium | **Tiago Oliveira** | 100% |
| US202 | See Services informations | M01 | Medium | **Tiago Oliveira** | 100% |
| US203 | Consult FAQ page | M01 | Medium | **Tiago Oliveira** | 100% |
| US204 | Consult Contacts page | M01 | Medium | **Tiago Oliveira** | 100% |
| US205 | See sports spaces details | M03 | High | **Gustavo** | 100% |
| US206 | Full-text Search | M03 | High | **Tiago Yin** | 100% |
| US207 | Exact Match Search | M03 | High | **Tiago Yin** | 100% |
| US208 | Search Filters | M03 | Medium | **Tiago Yin** | 100% |
| US209 | Search over multiple attributes | M03 | Medium | **Tiago Yin** | 100% |
| US210 | Placeholders | M01 | Medium | **Tiago Yin** | 100% |
| US211 | Contextual Error Messages | M01 | Medium | **Tiago Yin** | 100% |
| US212 | Contextual Help | M01 | Medium | **Tiago Yin** | 100% |
| US300 | View Profile | M02 | High | **Francisco** | 100% |
| US301 | Editing Profile | M02 | High | **Francisco** | 100% |
| US302 | Delete Profile | M02 | Medium | **Francisco** | 100% |
| US303 | Manage notifications | M02 | Medium | **Tiago Yin** | 100% |
| US304 | Upload/Update Profile Picture | M02 | Medium | **Francisco** | 100% |
| US400 | Book a sport space | M04 | High | **Tiago Oliveira** | 100% |
| US401 | Edit reservation | M04 | High | **Tiago Oliveira** | 100% |
| US402 | Cancel reservation | M04 | High | **Tiago Oliveira** | 100% |
| US403 | See Reservations | M04 | High | **Tiago Oliveira** | 100% |
| US404 | Review | M04 | Medium | **Gustavo** | 100% |
| US405 | Reservation Notification | M04 | Medium | **Tiago Yin** | 100% |
| US406 | Recommendations Algorithm | M03 | Low | **Francisco** | 100% |
| US407 | Favorites | M02 | Low | **Gustavo** | 100% |
| US500 | Creating new spaces | M03 | High | **Gustavo**, Francisco | 100% |
| US501 | Editing spaces details | M03 | High | **Gustavo**, Francisco | 100% |
| US502 | Delete or hide spaces | M03 | High | **Gustavo** | 100% |
| US503 | Setting schedules and capacity | M04 | Medium | **Gustavo** | 100% |
| US504 | Manage Reservations | M04 | Medium | **Tiago Oliveira** | 100% |
| US505 | Calendar Reservations | M04 | Medium | **Tiago Oliveira** | 100% |
| US506 | Respond to reviews | M04 | Medium | **Gustavo** | 100% |
| US507 | Reservation Notification | M04 | Medium | **Tiago Yin** | 100% |
| US508 | Discounts | M04 | Low | **Tiago Yin** | 100% |
| US600 | Support Administrator Accounts | M05 | Medium | **Gustavo** | 100% |
| US601 | Manage users accounts | M05 | High | **Tiago Yin**, Francisco | 100% |
| US602 | Manage sports spaces | M05 | Medium | **Francisco** | 100% |
| US603 | Deleting inappropriate reviews | M05 | Medium | **Francisco** | 100% |

---

## A10: Presentation

> This artifact corresponds to the presentation of the product.

### 1. Product presentation

> Brief presentation of the product and its main features (2 paragraphs max).
>
> Groups are expected to present the product using the delivered version. No presentation slides are required.

### 2. Video presentation

> Screenshot of the video plus the link to the lbawYYgg.mp4 file.
>
> * Upload the lbawYYgg.mp4 file to Moodle.
> * The video must not exceed 2 minutes.

---

## Revision history

Changes made to the first submission:

1. Item 1
2. ..

---

###GROUP25122, 22/12/2025
* Group member 1 Gustavo Lourenço up202306578@up.pt
* Group member 2 Tiago Oliveira, up202007448@up.pt
* Group member 3 Tiago Yin, up202306438@up.pt
* Group member 4 Francisco Gomes, up20306498@up.pt
