# PA: Product and Presentation

The SportsHub system is being developed as a web-based platform that connects people who want flexible sports options with sports facilities and service providers. It bridges the gap between users who want flexibility and businesses that want to optimize their underused spaces or promote their services in a wider market.

## A9: Product

The SportsHub platform is the result of a carefully designed information system, developed throughout stages A1 to A9. It is a web-based application built using PHP for dynamic web page generation, JavaScript to improve user interaction, and HTML/CSS for structure and presentation, with SQLite used as the backend database.

SportsHub's main goal is to bridge the gap between customers who value accessibility and availability and business owners who want to promote their spaces efficiently.

SportsHub is more than just a sports directory. It allows guests and registered customers to easily browse and book available sports activities, facilities, and services. Additionally, the platform offers filtering and search functionalities, allowing registered users to manage their profiles and leave reviews. The business owners may also add or edit their spaces.


### 1. Installation

```
docker run -d --name lbaw25122 -p 8001:80 gitlab.up.pt:5050/lbaw/lbaw2526/lbaw25122 

docker exec -it lbaw25122 bash 
```

### 2. Usage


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
| Banned user    | ullamcorper@aol.org       | HIC92UVB1RM |

## 2.3. Mail Trap, Email, Facebook and Google Credentials

| Platform | Email                          | Password        |
|----------|--------------------------------|-----------------|
| MailTrap | sportshub1@proton.me          | Sportshub#2025  |
| Email    | sportshub1@proton.me          | Sportshub#2025  |
| Google   | lbaw25122@tiagoanoliveira.pt  | sportshub       |
| Facebook | lbaw25122@tiagoanoliveira.pt  | sportshub       |

**Email login (for MailTrap identity confirmation):** https://account.proton.me/mail
### 3. Application Help

To improve usability and reduce user errors, several help mechanisms were implemented throughout the application. These include contextual help, informative placeholder text, and a dedicated FAQ page, providing both immediate and global assistance to users.
## FAQ

A dedicated FAQ (Frequently Asked Questions) page was created to provide centralized help for common doubts.
This page is accessible through the footer, allowing users to quickly find answers without contacting support and from any page they are on. 

![FAQ](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/raw/main/artifacts/PA/images/FAQ.png)

## Placeholders
Placeholder text is used inside input fields to guide users on what information should be entered.
This is implemented in the Create Account page, for example, where placeholders such as example usernames or email formats indicate valid input values.

By providing immediate visual guidance, placeholder text helps prevent invalid submissions and improves the overall form-filling experience, especially for first-time users.

![placeholder](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/raw/main/artifacts/PA/images/placeholder.png)

## Contextual Help

Contextual help is provided directly within the interface, close to where the user may need guidance.
A working example can be found in the Edit Profile page, where a button with a question mark may be used to open a small pop-up with hints. These hints clarify the expected format and purpose of each field (e.g., username, email, or birth date), helping users make correct changes without leaving the page.

![contextualhelp](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/raw/main/artifacts/PA/images/contextualhelp.png)


### 4. Input Validation

The input validation is the process of verifying whether the data entered by the user meets the expected requirements before being processed by the system.  
Client-side validation is performed before data is sent to the server. Its main purpose is to provide immediate feedback to the user and reduce unnecessary requests to the server. Using the example implementation below, which was done in the RegisterController, to validate if all fields comply with the rule defined for each of them. If they do not comply with the rule, the action is not allowed and returns an error message.

```
                   {{-- First Name --}}
                   <div>
                       <label class="block font-medium text-gray-700 mb-1">First Name <span class="text-red-500">*</span></label>
                       <input type="text" name="first_name"
                              value="{{ old('first_name') }}"
                              required minlength="2" maxlength="15"
                              pattern="[A-Za-z]+"
                              title="First name can only contain letters."
                              class="w-full border-gray-300 rounded-xl px-4 py-2 shadow-sm focus:ring-blue-500 focus:border-blue-500"
                              placeholder="John">
                   </div>


                   {{-- Surname --}}
                   <div>
                       <label class="block font-medium text-gray-700 mb-1">Surname <span class="text-red-500">*</span></label>
                       <input type="text" name="surname"
                              value="{{ old('surname') }}"
                              required minlength="2" maxlength="15"
                              pattern="[A-Za-z]+"
                              title="Surname can only contain letters."
                              class="w-full border-gray-300 rounded-xl px-4 py-2 shadow-sm focus:ring-blue-500 focus:border-blue-500"
                              placeholder="Doe">
                   </div>


                   {{-- Username --}}
                   <div>
                       <label class="block font-medium text-gray-700 mb-1">Username <span class="text-red-500">*</span></label>
                       <input type="text" name="user_name"
                              value="{{ old('user_name') }}"
                              required minlength="3" maxlength="20"
                              pattern="[A-Za-z0-9_]+"
                              title="Username can only contain letters, numbers, and underscores."
                              class="w-full border-gray-300 rounded-xl px-4 py-2 shadow-sm focus:ring-blue-500 focus:border-blue-500"
                              placeholder="User123">
                   </div>
```

Server-side validation is performed after the client sends the data, ensuring that only valid and secure data is processed and stored in the database. This validation is essential because client-side validation can be bypassed. Here is an example in the store method where the received data is validated using the $request->validate() method, which defines various validation rules. If any data does not comply with these rules, the request is automatically rejected, and the user receives an error message, preventing invalid data from being stored in the database.

```
   public function store(Request $request)
   {
       $request->validate([
           'first_name' => ['required|string|max:250'],
           'surname' => ['required|string|max:250'],
           'user_name' => ['required', 'string', 'max:255'],
           'email' => ['required', 'email', 'unique:user,email'],
           'phone_no' => ['required', 'string'],
           'birth_date' => ['required', 'date'],
           'password' => ['required', 'string', 'min:6'],
           'profile_pic_url' => ['nullable', 'image', 'max:2048'],
           'account_type' => ['required', 'in:customer,business'],
       ]);


       $profileImagePath = null;


       if ($request->hasFile('profile_pic_url')) {
           $profileImagePath = $request->file('profile_pic_url')->store(
               'images/uploads/profiles',
               'public'
           );
       }


       $user = User::create([
           'first_name' => $request->first_name,
           'surname' => $request->surname,
           'user_name' => $request->user_name,
           'email' => $request->email,
           'phone_no' => $request->phone_no,
           'birth_date' => $request->birth_date,
           'password' => Hash::make($request->password),
           'profile_pic_url' => $profileImagePath,
           'is_banned' => false,
           'is_deleted' => false,
       ]);


       Auth::login($user);


       return redirect()->route('users.show', $user->id)
           ->with('success', 'Conta criada com sucesso!');
   }

```

### 5. Check Accessibility and Usability

We obtained the following result when we checked the Accessibility and Usability:

Accessibility: https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/artifacts/PA/Checklist_de_Acessibilidade_-_SAPO_UX.pdf?ref_type=heads

Usability: https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/main/artifacts/PA/Checklist_de_Usabilidade.pdf?ref_type=heads

### 6. HTML & CSS Validation

#### HTML Validation
Home Page: [PDF RESULTS](https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/raw/main/artifacts/PA/HTML_Checker.pdf)

#### CSS Validation
Since we are using the Tailwind framework, and all CSS generated by it is automatically valid, we found no need for CSS validation.

### 7. Revisions to the Project

The following revisions were made to the database:

- Adding first name and surname attributes to the user table
- Adding types of ratings to comments
- Adding password_resets table for resetting the password
- Adding ban_appeal table for appealing a ban made by an admin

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

#### 8.2 User Stories and Modules

| Module | Specification |
| ------ | ------ |
| **M01**: Home Page and Static Pages | Web resources associated with home page and static pages with static content. Pages as Home Page, About Us, FAQ, Terms of Service, Contact Us are associated with this module. |
| **M02**: Authentication and Users Profiles | Web resources associated with authentication and user profiles management. Pages as Sign-in and Sign-up Page, Logout, Edit Profile, User profile are associated with this module. |
| **M03**: Sports Space Library | Web resources associated with creating, editing or viewing sports spaces details, searching/filtering and recommended spaces catalog and favorited spaces. |
| **M04**: Bookings and Reviews | Web resources associated with bookings and reviews. Which include making, seeing and managing own reservations. |
| **M05**: Administration Pages | Web resources associated with administration pages, as admin dashboard and managing users, sports spaces and reviews. |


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

This artifact contains a brief text and video presentation associated with the final product.

### 1. Product presentation

The SportsHub system is being developed as a web-based platform that connects people who want flexible sports options with sports facilities and service providers. It bridges the gap between users who want flexibility and businesses that want to optimize their underused spaces or promote their services in a wider market.

### 2. Video presentation

> Screenshot of the video plus the link to the lbawYYgg.mp4 file.
>
> * Upload the lbawYYgg.mp4 file to Moodle.
> * The video must not exceed 2 minutes.

## Revision history

Changes made to the first submission:

(Nothing)


### GROUP25122, 22/12/2025
* Group member 1 Gustavo Lourenço up202306578@up.pt
* Group member 2 Tiago Oliveira, up202007448@up.pt
* Group member 3 Tiago Yin, up202306438@up.pt
* Group member 4 Francisco Gomes, up20306498@up.pt
