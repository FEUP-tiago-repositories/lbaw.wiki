# EAP: Architecture Specification and Prototype

The SportsHub system is being developed as a web-based platform that connects people who want flexible sports options with sports facilities and service providers. It bridges the gap between users who want flexibility and businesses that want to optimize their underused spaces or promote their services in a wider market.

## A7: Web Resources Specification

This document aims to describe the architecture of our web application, detailing the available resources, their respective purposes, the supported CRUD operations, and the structure of responses, all conforming to the OpenAPI specification.

### 1. Overview

| Module | Specification |
| ------ | ------ |
| **M01**: Home Page and Static Pages | Web resources associated with home page and static pages with static content. Pages as Home Page, About Us, FAQ, Terms of Service, Contact Us are associated with this module. |
| **M02**: Authentication and Users Profiles | Web resources associated with authentication and user profiles management. Pages as Sign-in and Sign-up Page, Logout, Edit Profile, User profile are associated with this module. |
| **M03**: Sports Space Library | Web resources associated with creating, editing or viewing sports spaces details, searching/filtering and recommended spaces catalog and favorited spaces. |
| **M04**: Bookings and Reviews | Web resources associated with bookings and reviews. Which include making, seeing and managing own reservations. |
| **M05**: Administration Pages | Web resources associated with administration pages, as admin dashboard and managing users, sports spaces and reviews. |

### 2. Permissions

| Acronym | Name | Description |
| ------ | ------ | ------ |
| **VIS** | Visitor | Users without authentication |
| **USR** | User | Authenticated users |
| **CST** | Customer | User who can book and review sports spaces |
| **BOW** | Business Owner | User who can have its own sports spaces |
| **ADM** | Admin | Platform administrator  |

### 3. OpenAPI Specification

> OpenAPI specification in YAML format to describe the vertical prototype's web resources.

> Link to the `a7_openapi.yaml` file in the group's repository. https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/develop/a7_openapi.yaml

```yaml
openapi: 3.0.0

...
```

---

## A8: Vertical prototype

> Brief presentation of the artifact goals.

### 1. Implemented Features

#### 1.1. Implemented User Stories

> Identify the user stories that were implemented in the prototype.

| User Story | Name | Priority | Description |
|------------|------|----------|-------------|
| US100 | Sign-in | High | As a Visitor, I want to be able to authenticate into the system, so that I can access my profile and my bookings |
| US101 | Sign-up | High | As a Visitor, I want to be able to create an account in the system, so that I can access its main features |
| US200 | See Home Page | High | As a User, I want to access the home page, so that I can have access to main features and a brief presentation of the website |
| US201 | See About page | High | As a User, I want to see the about page, so that I can see a description about the main information of the website |
| US202 | See Services informations | High | As a User, I want to see the service's information, so I can understand how the website works |
| US203 | Consult FAQ page | High | As a User, I want to see the FAQ, so I can get answers to common questions |
| US204 | Consult Contacts page | High | As a User, I want to see the admin's contacts, so I can come in touch with the website creators |
| US205 | See sports spaces details | High | As a User, I want to see the details of the sports space I select, so that I can plan what to choose |
| US206 | Full-text Search | High | As a user, I want to perform full-text searches, so that I can find relevant sports, spaces or businesses based on partial matches or broader search terms |
| US207 | Exact Match Search | High | As a user, I want to be able to perform an exact match search, so that I can quickly find specific sports, spaces or businesses based on precise keywords |
| US300 | View Profile | High | As an Authenticated User, I want to be able to view my own profile, so that I can always check my own information |
| US301 | Editing Profile | High | As an Authenticated User, I want to be able to edit my own profile, so that I can update my information and change my profile picture |
| US400 | Book a sport space | High | As a Customer, I want to be able to book a sport space, so that I can ensure a slot in that space |
| US401 | Edit reservation | High | As a Customer, I want to be able to edit my future reservations, so that I can keep my reservations up-to-date |
| US402 | Cancel reservation | High | As a Customer, I want to be able to cancel a reservation I made, so that I can free up the space if I am unable to attend |
| US403 | See Reservations | High | As a Customer, I want to be able to see my future or past reservations, so that I can remember and review past reservations and keep me updated or edit my future reservations |
| US404 | Review a sport space | High | As a Customer, I want to review a sport space I have attended, so that other users can make informed decisions about the quality of each space |
| US500 | Creating new spaces | High | As a Business Owner, I want to be able to create new sports spaces, so that my clients can interact with my sports space |
| US501 | Editing spaces details | High | As a Business Owner, I want to be able to edit the details of my spaces, so that customers always have accurate and detailed information to help them decide and book |
| US502 | Delete or hide spaces | High | As a Business Owner, I want to delete or hide sports spaces, so that customers cannot see or try to book spaces that are no longer available |
| US503 | Setting sports spaces schedules and capacity | High | As a Business Owner, I want to set schedules and capacities for my sports spaces, so that my customers know when each spaces are available |
| US504 | Accepting, declining, modifing or canceling reservations | High | As a Business Owner, I want to be able to accept, decline, modify or cancel customer reservations, so that I can manage my availability efficiently and avoid scheduling conflicts |
| US600 | Manage users accounts | High | As an Admin, I want to manage user accounts, so that I can maintain control over access and ensure security by searching, viewing, creating, deleting, blocking/unblocking and editing user accounts |
| US601 | Manage sports spaces | High | As an Admin, I want to delete inappropriate sports spaces, so that the platform remains safe and trustworthy for all users |
| US602 | Deleting inappropriate reviews | High | As an Admin, I want to delete inappropriate comments, so that the platform remains respectful and welcoming for all users |


#### 1.2. Implemented Web Resources

> Identify the web resources that were implemented in the prototype.

##### Module M01: Home & Static Pages

| Web Resource Reference | URL |
|------------------------|-----|
| R101: Home Page | GET / |

##### Module M02: Authentication

| Web Resource Reference | URL |
|------------------------|-----|
| R201: Login Form | GET /sign-in |
| R202: Login Action | POST /sign-in |
| R203: Register Form | GET /sign-up |
| R204: Register Action | POST /sign-up |

##### Module M02: User Profiles

| Web Resource Reference | URL |
|------------------------|-----|
| R205: View User Profile | GET /users/{id} |
| R206: Edit User Profile Form | GET /users/{id}/edit |
| R206: Update User Profile Action | PATCH /users/{id} |

##### Module M03: Spaces

| Web Resource Reference | URL |
|------------------------|-----|
| R301: Create Space Form | GET /spaces/create |
| R302: Create Space Action | POST /spaces |
| R303: List Spaces | GET /spaces |
| R303: Search Spaces | GET /spaces/search |
| R304: View Space Details | GET /spaces/{space} |
| R305: Edit Space Form | GET /spaces/{space}/edit |
| R305: Update Space Action | PATCH /spaces/{space} |
| R306: Delete Space Action | DELETE /spaces/{space} |

##### Module M04: Bookings

| Web Resource Reference | URL |
|------------------------|-----|
| R405: View User Reservations | GET /users/{user_id}/my_reservations |
| R405: Edit Booking Form | GET /bookings/{booking}/edit |

##### Module M05: Admin Routes

| Web Resource Reference | URL |
|------------------------|-----|
| R502: List All Users | GET /admin/users |
| R503: View User Details | GET /admin/users/{id} |
| R504: Edit User Form | GET /admin/users/{id}/edit |
| R504: Update User Action | PATCH /admin/users/{id} |
| R505: Delete User Action | DELETE /admin/users/{id} |
| R508: Ban User Action | POST /admin/users/{id}/ban |
| R509: Unban User Action | POST /admin/users/{id}/unban |

### 2. Prototype

> Command to start the Docker image from the group's Container Registry. User credentials necessary to test all features. Link to the source code in the group's Git repository.

---

### Credentials

#### Customer

Email: nibh.quisque.nonummy@hotmail.edu

Password: NXV25EBT2MC

#### Business Owner

Email: dolor.nulla@protonmail.couk

Password: PDF81OMZ4CZ


## Revision history

Changes made to the first submission:

1. Item 1
2. ..

---

### GROUP25122, 27/11/2025

- Group member 1 Gustavo Lourenço up202306578@up.pt
- Group member 2 Tiago Oliveira, up202007448@up.pt
- Group member 3 Tiago Yin, up202306438@up.pt
- Group member 4 Francisco Gomes, up20306498@up.pt