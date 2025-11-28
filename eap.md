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

OpenAPI specification in YAML format to describe the vertical prototype's web resources.

Link to the a7_openapi.yaml file in the group's repository: https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/blob/develop/a7_openapi.yaml

```yaml
openapi: 3.0.0

info:
  version: "1.0"
  title: "SportsHub Web API"
  description: "Web Resources Specification (A7)"

servers:
  - url: http://localhost:8000
    description: "SportsHub Production Server"

externalDocs:
  description: "SportsHub Wiki"
  url: https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122/-/wikis/home

tags:
  - name: "M01: Home Page and Static Pages"
  - name: "M02: Authentication and Users Profiles"
  - name: "M03: Sports Space Library"
  - name: "M04: Bookings and Reviews"
  - name: "M05: Administration Pages"

paths:
  # ==========================================
  # M01: Home Page and Static Pages
  # ==========================================
  /:
    get:
      operationId: R101
      summary: "R101: Home Page"
      description: "Show the home page of the Sports Hub. Access: VIS, USR"
      tags:
        - "M01: Home Page and Static Pages"
      responses:
        "200":
          description: "Ok. Show Home Page UI."
  /about-us:
    get:
      operationId: R102
      summary: "R102: About Us"
      description: "Show the about us page of the Sports Hub. Access: VIS, USR"
      tags:
        - "M01: Home Page and Static Pages"
      responses:
        "200":
          description: "Ok. Show About Us UI."
  /faq:
    get:
      operationId: R103
      summary: "R103: FAQ"
      description: "Show the FAQ page of the Sports Hub. Access: VIS, USR"
      tags:
        - "M01: Home Page and Static Pages"
      responses:
        "200":
          description: "Ok. Show FAQ UI."
  /terms-of-service:
    get:
      operationId: R104
      summary: "R104: Terms of Service"
      description: "Show the terms of service page of the Sports Hub. Access: VIS, USR"
      tags:
        - "M01: Home Page and Static Pages"
      responses:
        "200":
          description: "Ok. Show Terms of Service UI."
  /contact-us:
    get:
      operationId: R105
      summary: "R105: Contact Us"
      description: "Show the Contact Us page of the Sports Hub. Access: VIS, USR"
      tags:
        - "M01: Home Page and Static Pages"
      responses:
        "200":
          description: "Ok. Show Contact Us UI."

  # ==========================================
  # M02: Authentication and User Profiles
  # ==========================================
  /sign-in:
    get:
      operationId: R201
      summary: "R201: Sign-in Form"
      description: "Provide Sign-in form of the Sports Hub. Access: VIS"
      tags:
        - "M02: Authentication and Users Profiles"
      responses:
        "200":
          description: "Ok. Show Sign-in UI."
    post:
      operationId: R202
      summary: "R202: Sign-in Action"
      description: "Processes the sign-in form submission. Access: VIS"
      tags:
        - "M02: Authentication and Users Profiles"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:
                  type: string
                password:
                  type: string
              required:
                - email
                - password
      responses:
        "302":
          description: "Redirect after processing the sign-in credentials."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Successful authentication. Redirect to home page."
                302Error:
                  description: "Failed authentication. Redirect to sign-in form."
                  value: "/sign-in"
  /sign-up:
    get:
      operationId: R203
      summary: "R203: Sign-up Form"
      description: "Provide new users registration form of the Sports Hub. Access: VIS"
      tags:
        - "M02: Authentication and Users Profiles"
      responses:
        "200":
          description: "Ok. Show Sign-up UI."
    post:
      operationId: R204
      summary: "R204: Sign-up Action"
      description: "Processes the new user registration form submission. Access: VIS"
      tags:
        - "M02: Authentication and Users Profiles"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                user_name:
                  type: string
                phone_no:
                  type: string
                birth_date:
                  type: string
                email:
                  type: string
                password:
                  type: string
              required:
                - user_name
                - phone_no
                - birth_date
                - email
                - password
      responses:
        "302":
          description: "Redirect after processing the new user information."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Successful authentication. Redirect to home page."
                302Error:
                  description: "Failed authentication. Redirect to sign-in form."
                  value: "/sign-in"


  /users/{id}:
    get:
      operationId: R205
      summary: "R205: View user profile"
      description: "Show the individual user profile. Access: USR"
      tags:
        - "M02: Authentication and Users Profiles"
      parameters:
        - in: path
          name: id
          schema:
            type: string
          required: true
      responses:
        "200":
          description: "Ok. Show user profile UI."
    patch:
      operationId: R206
      summary: "R206: Edit user profile"
      description: "Allows an authenticated user to update their profile information. Access: USR"
      tags:
        - "M02: Authentication and Users Profiles"
      parameters:
        - in: path
          name: id
          schema:
            type: string
          required: true
          description: "ID of the user to be updated."
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                user_name:
                  type: string
                phone_number:
                  type: string
                birth_date:
                  type: string
                  format: date
                email:
                  type: string
                  format: email
              required:
                - email
      responses:
        "302":
          description: "Redirects to the user profile page after updating."
          headers:
            location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Successful account creation. Redirect to profile page."
                  value: "/users/{id}"
        "400":
          description: "Invalid data submitted."
        "401":
          description: "User not authenticated."
        "403":
          description: "User trying to edit a profile that is not theirs."
  /logout:
    post:
      operationId: R207
      summary: "R207: Logout Action"
      description: "Logout the current authenticated user. Access: USR"
      tags:
        - "M02: Authentication and Users Profiles"
      responses:
        "302":
          description: "Redirect after processing logout."
          headers:
            location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Successful logout. Redirect to login form."
                  value: "/login"

  # ==========================================
  # M03:  Sports Space Library
  # ==========================================

  /spaces/create:
    get:
      operationId: R301
      summary: "R301: Add Space Form"
      description: "Provide the form to create a new space in Sports Hub. Access: BOW"
      tags:
        - "M03: Sports Space Library"
      responses:
        "200":
          description: "Ok. Show Add Space UI."

  /spaces:
    get:
      operationId: R303
      summary: "R303: Search and filter sports spaces"
      description: >
        Returns a list of sports spaces matching the search query and/or sport type.
        Supports full-text search over the space title and description.
        Access: VIS, USR
      tags:
        - "M03: Sports Space Library"

      parameters:
        - in: query
          name: q
          required: false
          schema:
            type: string
          description: "Full-text search query matching title or description."

        - in: query
          name: sport_type
          required: false
          schema:
            type: string
          description: "Filter spaces by sport type."

      responses:
        "200":
          description: "HTML page listing sports spaces."
          content:
            text/html:
              schema:
                type: string
                example: "<html><body>Spaces list page</body></html>"
        "400":
          description: "Invalid search or filter parameters."
    post:
      operationId: R302
      summary: "R302: Add Space Action"
      description: "Process the creation of a new sports space. Access: BOW"
      tags:
        - "M03: Sports Space Library"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                title:
                  type: string
                sport_type_id:
                  type: integer
                phone_no:
                  type: string
                description:
                  type: string
                email:
                  type: string
                address:
                  type: string
              required:
                - title
                - sport_type_id
                - phone_no
                - email
                - address
      responses:
        "302":
          description: "Redirect after processing the new space information."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Space successfully added. Redirect to space page."
                302Error:
                  description: "Failed to create space. Redirect to Add Space form."
                  value: "/spaces/create"

  /spaces/{space_id}:
    get:
      operationId: R304
      summary: "R304: View a space's page"
      description: "Show a space's page with all of its details. Access: VIS, USR"
      tags:
        - "M03: Sports Space Library"
      parameters:
        - in: path
          name: space_id
          schema:
            type: string
          required: true
          description: "ID of the space to view."
      responses:
        "200":
          description: "Ok. Show space page UI."

    patch:
      operationId: R305
      summary: "R305: Edit space information"
      description: "Allows the owner of a sports space to update its details. Access: BOW"
      tags:
        - "M03: Sports Space Library"
      parameters:
        - in: path
          name: space_id
          schema:
            type: string
          required: true
          description: "ID of the space to be updated."

      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                title:
                  type: string
                  description: "Updated space title"
                sport_type_id:
                  type: integer
                phone_no:
                  type: string
                  description: "Updated contact phone number"
                description:
                  type: string
                  description: "Updated space description"
                email:
                  type: string
                  format: email
                  description: "Updated contact email"
                address:
                  type: string
                  description: "Updated location address"
              required:
                - title
                - sport_type
                - phone_number
                - email
                - address
      responses:
        "302":
          description: "Ok. Space updated successfully."
          headers:
            location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Successful update. Redirect to space page."
                  value: "/spaces/{space_id}"

        "400":
          description: "Invalid data submitted."
        "401":
          description: "User not authenticated."
        "403":
          description: "User attempting to edit a space they do not own."
        "404":
          description: "Space not found."
    delete:
      operationId: R306
      summary: "R306: Delete space"
      description: "Allows the owner of a sports space to delete it. Access: BOW"
      tags:
        - "M03: Sports Space Library"
      parameters:
        - in: path
          name: space_id
          required: true
          schema:
            type: string
          description: "ID of the space to delete."
      responses:
        "302":
          description: "Space deleted successfully."
          headers:
            location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Successful delete. Redirect to general spaces page."
                  value: "/spaces"
        "401":
          description: "User not authenticated."
        "403":
          description: "User attempting to delete a space they do not own."
        "404":
          description: "Space not found."
  /spaces/{space_id}/favorite:
    post:
      operationId: R307
      summary: "R307: Mark space as favorite"
      description: "Sets is_favorite = true for the Customer. Access: CST"
      tags:
        - "M03: Sports Space Library"
      parameters:
        - in: path
          name: space_id
          required: true
          schema:
            type: string
          description: "ID of the space to mark as favorite."
      responses:
        "200":
          description: "Space favorited successfully."
          content:
            application/json:
              schema:
                type: object
                properties:
                  space_id:
                    type: string
                  is_favorite:
                    type: boolean
                    example: true
        "401":
          description: "User not authenticated."
        "404":
          description: "Space not found."
    patch:
      operationId: R308
      summary: "R308: Unfavorite space"
      description: "Sets is_favorite = false for the Customer. Access: CST"
      tags:
        - "M03: Sports Space Library"
      parameters:
        - in: path
          name: space_id
          required: true
          schema:
            type: string
          description: "ID of the space to unfavorite."

      requestBody:
        required: false
        content:
          application/json:
            schema:
              type: object
              description: "No request body is needed for this operation."

      responses:
        "200":
          description: "Space unfavorited successfully."
          content:
            application/json:
              schema:
                type: object
                properties:
                  space_id:
                    type: string
                  is_favorite:
                    type: boolean
                    example: false
        "401":
          description: "User not authenticated."
        "404":
          description: "Space not found."

  #=========================================
  # M04: Bookings and Reviews paths
  #========================================
  /api/space/{space_id}/reviews:
    get:
      operationId: R401
      summary: "R401: Get space Reviews API."
      description: "Searches and lists all reviews of a specific space (space_id) and returns the results as JSON. Access: VIS,USR"
      tags:
        - "M04: Bookings and Reviews"
      parameters:
        - in: path
          name: space_id
          schema:
            type: integer
          required: true
          description: "ID of the sport space"
      responses:
        "200":
          description: "Ok. A list of reviews"
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: integer
                    customer_id:
                      type: integer
                    time_stamp:
                      type: string
                      format: date-time
                    environment_rating:
                      type: integer
                      minimum: 1
                      maximum: 5
                    equipment_rating:
                      type: integer
                      minimum: 1
                      maximum: 5
                    service_rating:
                      type: integer
                      minimum: 1
                      maximum: 5
        "404":
          description: "Space not found"
        "400":
          description: "Invalid space_id"
    post:
      operationId: R402
      summary: "R402: Post a Review API."
      description: "Allows authenticated users to submit a review for a specific space. Access: CST"
      tags:
        - "M04: Bookings and Reviews"
      parameters:
        - in: path
          name: space_id
          schema:
            type: integer
          required: true
          description: "ID of the sport space being reviewed"
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                customer_id:
                  type: integer
                  description: "ID of the customer submitting the review"
                environment_rating:
                  type: integer
                  minimum: 1
                  maximum: 5
                  description: "Rating for the equipment (1-5)"
                equipment_rating:
                  type: integer
                  minimum: 1
                  maximum: 5
                  description: "Rating for the equipment (1-5)"
                service_rating:
                  type: integer
                  minimum: 1
                  maximum: 5
                  description: "Rating for the service (1-5)"
                comment:
                  type: string
                  description: "Comment about the space"
      responses:
        "201":
          description: "Review successfully created"
        "400":
          description: "Invalid input data"
        "401":
          description: "Unauthorized. User must be authenticated"
        "404":
          description: "Space not found"

  /api/review/{review_id}/response:
    get:
      operationId: R403
      summary: "R403: Get Response to a Review API."
      description: "Fetches the response to a specific review. Access: VIS, USR"
      tags:
        - "M04: Bookings and Reviews"
      parameters:
        - in: path
          name: review_id
          schema:
            type: integer
          required: true
          description: "ID of the review whose response is being fetched"
      responses:
        "200":
          description: "Response successfully fetched"
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: integer
                    description: "ID of the response"
                  owner_id:
                    type: integer
                    description: "ID of the business owner who submitted the response"
                  review_id:
                    type: integer
                    description: "ID of the review being responded to"
                  text:
                    type: string
                    description: "The content of the response"
                  time_stamp:
                    type: string
                    format: date-time
                    description: "The timestamp of when the response was created"
        "404":
          description: "Response not found"
        "400":
          description: "Invalid review_id"

    post:
      operationId: R404
      summary: "R404: Post a Response to a Review API."
      description: "Allows a business owner to respond to a specific review. Access: BOW"
      tags:
        - "M04: Bookings and Reviews"
      parameters:
        - in: path
          name: review_id
          schema:
            type: integer
          required: true
          description: "ID of the review being responded to"
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                owner_id:
                  type: integer
                  description: "ID of the business owner submitting the response"
                text:
                  type: string
                  maxLength: 300
                  description: "The content of the response."
      responses:
        "201":
          description: "Response successfully created"
        "400":
          description: "Invalid input data"
        "401":
          description: "Unauthorized. User must be authenticated and be a business owner"
        "404":
          description: "Review not found"

  ## Booking paths
  /user/{user_id}/my_reservations:
    get:
      operationId: R405
      summary: "R405: Get my reservations page data."
      description: "Fetches all data required to render the My Reservations page for a specific user. Access: CST"
      tags:
        - "M04: Bookings and Reviews"
      parameters:
        - in: path
          name: user_id
          schema:
            type: integer
          required: true
          description: "ID of the user whose reservations page is being rendered"
      responses:
        "200":
          description: "Page successfully rendered"
        "401":
          description: "Unauthorized. User must be authenticated."
        "404":
          description: "User not found"

  /api/space/{space_id}/schedule/{schedule_id}/bookings:
    post:
      operationId: R406
      summary: "R406: Create a Booking API."
      description: "Allows a user to create a booking for a specific space and schedule. Access: CST"
      tags:
        - "M04: Bookings and Reviews"
      parameters:
        - in: path
          name: space_id
          schema:
            type: integer
          required: true
          description: "ID of the space for which the booking is being created."
        - in: path
          name: schedule_id
          schema:
            type: integer
          required: true
          description: "ID of the schedule associated with the booking"
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                customer_id:
                  type: integer
                  description: "ID of the customer creating the booking"
      responses:
        "201":
          description: "Booking successfully created"
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: integer
                    description: "ID of the newly created booking"
                  message:
                    type: string
                    example: "Booking successfully created"
      "400":
        description: "Invalid input data"
      "401":
        description: "Unauthorized. USer must be authenticated"
      "404":
        description: "Space or schedule not found"

    put:
      operationId: R407
      summary: "R407: Edit a Booking API."
      description: "Allows a user to edit an existing booking for a specific space and schedule. Access: CST"
      tags:
        - "M04: Bookings and Reviews"
      parameters:
        - in: path
          name: space_id
          schema:
            type: integer
          required: true
          description: "ID of the space associated with the booking."
        - in: path
          name: schedule_id
          schema:
            type: integer
          required: true
          description: "ID of the schedule associated with the booking."
        - in: path
          name: booking_id
          schema:
            type: integer
          required: true
          description: "ID of the booking being edited."
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                new_schedule_id:
                  type: integer
                  description: "ID of the new schedule associated with the booking."
                duration:
                  type: integer
                  description: "Total duration of the booking in minutes."
                  minimum: 15
                number_of_persons:
                  type: integer
                  description: "Number of persons for the booking."
                  minimum: 1
                payment_provider_ref:
                  type: string
                  description: "Reference from the payment provider."
      responses:
        "200":
          description: "Booking successfully updated"
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  booking_id:
                    type: string
                    description: "ID of the updated booking."
                  requires_payment:
                    type: boolean
                    description: "Indicates if additional payment is required."
                  additional_payment:
                    type: number
                    format: float
                    description: "Amount of additional payment required, if any."

        "400":
          description: "Invalid input data"
        "401":
          description: "Unauthorized. User must be authenticated."
        "404":
          description: "Booking not found."

  /api/space/{space_id}/schedule/{schedule_id}/bookings/{booking_id}/cancel:
    patch:
      operationId: R408
      summary: "R408: Cancel a Booking API."
      description: "Allows a user to cancel an existing booking for a specific space and schedule. Access: CST"
      tags:
        - "M04: Bookings and Reviews"
      parameters:
        - in: path
          name: space_id
          schema:
            type: integer
          required: true
          description: "ID of the space associated with the booking."
        - in: path
          name: schedule_id
          schema:
            type: integer
          required: true
          description: "ID of the schedule associated with the booking."
        - in: path
          name: booking_id
          schema:
            type: integer
          required: true
          description: "ID of the booking being canceled."
      requestBody:
        required: false
        content:
          application/json:
            schema:
              type: object
              description: "No request body is required for canceling a booking."
      responses:
        "200":
          description: "Booking successfully canceled"
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    examle: true
                  message:
                    type: string
                    example: "Booking successfully canceled."
        "400":
          description: "Invalid input data"
        "401":
          description: "Unauthorized. User must be authenticated."
        "404":
          description: "Booking not found."

  # ==========================================
  # M05: Administration Pages
  # ==========================================

  /admin:
    get:
      operationId: R501
      summary: 'R501: Admin Dashboard'
      description: 'Show admin dashboard with platform statistics and overview. Access: ADM'
      tags:
        - 'M05: Administration Pages'
      responses:
        '200':
          description: 'Ok. Show admin dashboard UI with statistics (total users, active spaces, bookings, revenue, etc.)'
        '403':
          description: 'Forbidden.'

  /admin/users:
    get:
      operationId: R502
      summary: 'R502: Manage Users Page'
      description: 'Show user management page with search and filters. Access: ADM'
      tags:
        - 'M05: Administration Pages'
      parameters:
        - in: query
          name: search
          schema:
            type: string
          description: 'Search users by name, email or phone number'
        - in: query
          name: type
          schema:
            type: string
            enum: [all, customer, business_owner]
          description: 'Filter by user type'
        - in: query
          name: status
          schema:
            type: string
            enum: [all, active, banned, deleted]
          description: 'Filter by user status'
        - in: query
          name: sort
          schema:
            type: string
            enum: [name_asc, name_desc, created_asc, created_desc]
          description: 'Sort order'
        - in: query
          name: page
          schema:
            type: integer
            default: 1
        - in: query
          name: limit
          schema:
            type: integer
            default: 20
      responses:
        '200':
          description: 'Ok. Show users management UI with search results'
        '403':
          description: 'Forbidden. User is not an admin'

  /admin/users/{id}:
    get:
      operationId: R503
      summary: 'R503: View User Details (Admin)'
      description: 'View detailed information about a specific user. Access: ADM'
      tags:
        - 'M05: Administration Pages'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        '200':
          description: 'Ok. Show user details UI with full information, activity history, bookings, reviews'
        '403':
          description: 'Forbidden'
        '404':
          description: 'User not found'

    patch:
      operationId: R504
      summary: 'R504: Edit User Account (Admin)'
      description: 'Edit user account information as admin. Access: ADM'
      tags:
        - 'M05: Administration Pages'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                user_name:
                  type: string
                phone_number:
                  type: string
                email:
                  type: string
                  format: email
                account_type:
                  type: string
                  enum: [customer, business_owner]
      responses:
        '200':
          description: 'Ok. User account updated successfully'
        '400':
          description: 'Bad Request. Invalid data'
        '403':
          description: 'Forbidden'
        '404':
          description: 'User not found'

    delete:
      operationId: R505
      summary: 'R505: Delete User Account (Admin)'
      description: 'Permanently delete a user account. Reviews are kept but anonymized (BR10). Access: ADM'
      tags:
        - 'M05: Administration Pages'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        '302':
          description: 'Redirect after deleting user account'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'User deleted successfully. Redirect to users management'
                  value: '/admin/users'
        '403':
          description: 'Forbidden'
        '404':
          description: 'User not found'

  /admin/users/create:
    get:
      operationId: R506
      summary: 'R506: Create User Form (Admin)'
      description: 'Show form to create new user account. Access: ADM'
      tags:
        - 'M05: Administration Pages'
      responses:
        '200':
          description: 'Ok. Show create user UI'
        '403':
          description: 'Forbidden'

    post:
      operationId: R507
      summary: 'R507: Create User Action (Admin)'
      description: 'Create new user account as admin. Access: ADM'
      tags:
        - 'M05: Administration Pages'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                user_name:
                  type: string
                phone_number:
                  type: string
                birth_date:
                  type: string
                  format: date
                email:
                  type: string
                  format: email
                password:
                  type: string
                  format: password
                account_type:
                  type: string
                  enum: [customer, business_owner]
              required:
                - user_name
                - phone_number
                - birth_date
                - email
                - password
                - account_type
      responses:
        '302':
          description: 'Redirect after user creation'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'User created successfully'
                  value: '/admin/users/{id}'
                302Error:
                  description: 'Failed to create user'
                  value: '/admin/users/create'
        '400':
          description: 'Bad Request'
        '403':
          description: 'Forbidden'

  /admin/users/{id}/ban:
    post:
      operationId: R508
      summary: 'R508: Ban User'
      description: 'Ban/block a user account. Banned customers cannot make reservations or leave reviews. Banned business owners cannot create/edit spaces or respond to reviews (BR22). Access: ADM'
      tags:
        - 'M05: Administration Pages'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                motive:
                  type: string
                  description: 'Reason for banning the user'
              required:
                - motive
      responses:
        '302':
          description: 'Redirect after banning user'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'User banned successfully'
                  value: '/admin/users/{id}'
        '400':
          description: 'Bad Request'
        '403':
          description: 'Forbidden'
        '404':
          description: 'User not found'

  /admin/users/{id}/unban:
    post:
      operationId: R509
      summary: 'R509: Unban User'
      description: 'Unban/unblock a user account. Access: ADM'
      tags:
        - 'M05: Administration Pages'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        '302':
          description: 'Redirect after unbanning user'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'User unbanned successfully'
                  value: '/admin/users/{id}'
        '403':
          description: 'Forbidden'
        '404':
          description: 'User not found'

  /admin/spaces:
    get:
      operationId: R511
      summary: 'R511: Manage Spaces Page'
      description: 'Show sports spaces management page. Access: ADM'
      tags:
        - 'M05: Administration Pages'
      parameters:
        - in: query
          name: search
          schema:
            type: string
          description: 'Search spaces by name, owner or sport type'
        - in: query
          name: status
          schema:
            type: string
            enum: [all, active, closed, permanently_closed]
          description: 'Filter by space status'
        - in: query
          name: sport_type
          schema:
            type: string
          description: 'Filter by sport type'
        - in: query
          name: sort
          schema:
            type: string
            enum: [name_asc, name_desc, created_asc, created_desc, rating_desc]
          description: 'Sort order'
        - in: query
          name: page
          schema:
            type: integer
            default: 1
        - in: query
          name: limit
          schema:
            type: integer
            default: 20
      responses:
        '200':
          description: 'Ok. Show spaces management UI'
        '403':
          description: 'Forbidden'

  /admin/spaces/{id}:
    get:
      operationId: R512
      summary: 'R512: View Space Details (Admin)'
      description: 'View detailed information about a sports space. Access: ADM'
      tags:
        - 'M05: Administration Pages'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        '200':
          description: 'Ok. Show space details with full information, owner, bookings, reviews'
        '403':
          description: 'Forbidden'
        '404':
          description: 'Space not found'

    delete:
      operationId: R513
      summary: 'R513: Delete Space (Admin)'
      description: 'Delete inappropriate sports space. When permanently closed, future reservations are cancelled and only spaceId, name and main image are kept (BR20). Access: ADM'
      tags:
        - 'M05: Administration Pages'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                reason:
                  type: string
                  description: 'Reason for deleting the space'
                permanent:
                  type: boolean
                  description: 'If true, permanently delete space (BR20)'
              required:
                - reason
      responses:
        '302':
          description: 'Redirect after deleting space'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Space deleted successfully'
                  value: '/admin/spaces'
        '403':
          description: 'Forbidden'
        '404':
          description: 'Space not found'

  /admin/spaces/{id}/close:
    post:
      operationId: R514
      summary: 'R514: Close Space Temporarily (Admin)'
      description: 'Temporarily close a sports space. Future reservations are cancelled (BR19). Access: ADM'
      tags:
        - 'M05: Administration Pages'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                reason:
                  type: string
              required:
                - reason
      responses:
        '302':
          description: 'Redirect after closing space'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Space closed successfully'
                  value: '/admin/spaces/{id}'
        '403':
          description: 'Forbidden'
        '404':
          description: 'Space not found'

  /admin/spaces/{id}/reopen:
    post:
      operationId: R515
      summary: 'R515: Reopen Space (Admin)'
      description: 'Reopen a temporarily closed space. Access: ADM'
      tags:
        - 'M05: Administration Pages'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        '302':
          description: 'Redirect after reopening space'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Space reopened successfully'
                  value: '/admin/spaces/{id}'
        '403':
          description: 'Forbidden'
        '404':
          description: 'Space not found'

  /admin/reviews:
    get:
      operationId: R516
      summary: 'R516: Manage Reviews Page'
      description: 'Show reviews management page with filters. Access: ADM'
      tags:
        - 'M05: Administration Pages'
      parameters:
        - in: query
          name: search
          schema:
            type: string
          description: 'Search reviews by content, reviewer or space name'
        - in: query
          name: filter
          schema:
            type: string
            enum: [all, flagged, recent, low_rating]
          description: 'Filter reviews'
        - in: query
          name: rating
          schema:
            type: integer
            minimum: 1
            maximum: 5
          description: 'Filter by rating'
        - in: query
          name: sort
          schema:
            type: string
            enum: [date_desc, date_asc, rating_desc, rating_asc]
        - in: query
          name: page
          schema:
            type: integer
            default: 1
        - in: query
          name: limit
          schema:
            type: integer
            default: 20
      responses:
        '200':
          description: 'Ok. Show reviews management UI'
        '403':
          description: 'Forbidden'

  /admin/reviews/{id}:
    get:
      operationId: R517
      summary: 'R517: View Review Details (Admin)'
      description: 'View detailed information about a review. Access: ADM'
      tags:
        - 'M05: Administration Pages'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        '200':
          description: 'Ok. Show review details with context, space, reviewer information'
        '403':
          description: 'Forbidden'
        '404':
          description: 'Review not found'

    delete:
      operationId: R518
      summary: 'R518: Delete Review (Admin)'
      description: 'Delete inappropriate review or comment. Access: ADM'
      tags:
        - 'M05: Administration Pages'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                reason:
                  type: string
                  description: 'Reason for deleting the review'
              required:
                - reason
      responses:
        '302':
          description: 'Redirect after deleting review'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Review deleted successfully'
                  value: '/admin/reviews'
        '403':
          description: 'Forbidden'
        '404':
          description: 'Review not found'
```

---

## A8: Vertical prototype

### 1. Implemented Features

#### 1.1. Implemented User Stories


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
The prototype Docker image is available at GitLab's Container Registry and can be run with:

```
docker run --rm -d --name lbaw25122 -p 8001:80 \

gitlab.up.pt:5050/lbaw/lbaw25122 
```

The application will be available at http://localhost:8001

---

### Credentials

#### Customer

Email: nibh.quisque.nonummy@hotmail.edu

Password: NXV25EBT2MC

#### Business Owner

Email: dolor.nulla@protonmail.couk

Password: PDF81OMZ4CZ

The submitted version of the code is available at https://gitlab.up.pt/lbaw/lbaw2526/lbaw25122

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