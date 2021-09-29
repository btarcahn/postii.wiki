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

prefix: `/api/v1/`

## Creators


## BasicPosters


## Quests


## ErrMsgs

