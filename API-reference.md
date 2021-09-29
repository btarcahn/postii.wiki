Quick tip 💡: check the `/config/routes.rb` file or open Shell and run

````
bin/rails resources
````

to get a list of available APIs in this project 😁.

# Authentication

**postii** uses a very simple JWT authentication system. While a more complicated one is in development, simply follow this document to do authentication.

### Register an account

POST `/auth/sign_up/`

Params example:

````
{ "user": { "email": "example@email.com", "password": "@nypassW0rd", "password_confirmation": "@nypassW0rd" } }
````

### Sign in

POST `/auth/sign_in/`

Params example:
````
{ "user": { "email": "example@email.com", "password": "@nypassW0rd" } }
````

You'll receive a JWT token, attach it to the `Authorization` **header** in your future HTTP requests to clear authentication.

### Sign out

DELETE `/auth/sign_out/`



# API v1


## Creators

**Attributes:** `creator_name`, `email_address`, `sector_code`, `prefix_code`.


<br>

`/api/v1/creators/`

available: GET, POST (equivalent to `:index`, `:create`).

Params example:

````
{ "creator": { "creator_name": "guest", "email_address": "guest@postii.com", "sector_code": "aaa", "prefix_code": "abc" } }
````

`/api/v1/creators/:id`

available: GET, PATCH, DESTROY (equivalent to `:show`, `:update`, `:delete`).

Params example:

````
{ "creator": { "creator_name": "guest", "email_address": "guest@postii.com", "sector_code": "aaa", "prefix_code": "abc" } }
````

## BasicPosters

Attributes: "creator_id", "poster_id", "title", "description", "security_question", "security_answer", "passcode".


<br>

`/api/v1/basic_posters/`

available: GET, POST (equivalent to `:index`, `:create`)

Params example:

````
{ "basic_poster": {
    "creator_id": 1,
    "poster_id": "test12345678",
    "title": "a test poster",
    "description": "just a test poster",
    "security_question": "is this a question?",
    "security_answer": "yes, it is!",
    "passcode": "1234
  }
}
````

`/api/v1/basic_posters/:id`

available: GET, PATCH, DELETE (equivalent to `:show`, `:update`, `:destroy`)

Params example: same as the above

## Quests


## ErrMsgs

