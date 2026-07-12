# SpringSecEx

This is a Spring Boot security demo project that shows a simple JWT-based authentication flow backed by Spring Security, JPA, and PostgreSQL.

The core idea is:

1. A user registers with a username and password.
2. The password is hashed with BCrypt before saving to the database.
3. The user logs in with their raw password.
4. Spring Security verifies the password against the stored hash.
5. If authentication succeeds, the app generates a JWT.
6. The client sends that JWT on every protected request in the `Authorization` header.
7. A custom filter validates the JWT and places the authenticated user into the security context.

## What This Project Demonstrates

This repo is useful if you want to revise the main Spring Security concepts in one place:

- Authentication vs authorization
- Password hashing with BCrypt
- `UserDetailsService` and `UserDetails`
- `AuthenticationManager` and `DaoAuthenticationProvider`
- Stateless session handling with JWT
- Custom security filters with `OncePerRequestFilter`
- How Spring Security builds an authenticated request from a bearer token

## High-Level Architecture

The flow is built around these classes:

- [SecurityConfig](src/main/java/com/vaidik/SpringSecEx/config/SecurityConfig.java) configures Spring Security.
- [UserService](src/main/java/com/vaidik/SpringSecEx/service/UserService.java) handles registration and login.
- [MyUserDetailsService](src/main/java/com/vaidik/SpringSecEx/service/MyUserDetailsService.java) loads users from the database for Spring Security.
- [JWTService](src/main/java/com/vaidik/SpringSecEx/service/JWTService.java) creates and validates JWTs.
- [JwtFilter](src/main/java/com/vaidik/SpringSecEx/config/JwtFilter.java) checks the `Authorization` header on every request.
- [Users](src/main/java/com/vaidik/SpringSecEx/model/Users.java) is the JPA entity stored in PostgreSQL.
- [UserRepo](src/main/java/com/vaidik/SpringSecEx/repo/UserRepo.java) queries users by username.

## Request Flow

### 1. Registration

The `/register` endpoint accepts a user payload and stores it in the database.

Before saving, `UserService.register()` hashes the password with BCrypt:

```java
user.setPassword(encoder.encode(user.getPassword()));
```

This means the database never stores the raw password. It stores a one-way hash instead.

### 2. Login

The `/login` endpoint accepts username and password.

`UserService.verify()` sends them to the `AuthenticationManager`:

```java
authManager.authenticate(new UsernamePasswordAuthenticationToken(user.getUsername(), user.getPassword()));
```

That manager delegates to the `DaoAuthenticationProvider` configured in `SecurityConfig`. The provider uses:

- `MyUserDetailsService` to load the user from the database
- `BCryptPasswordEncoder` to compare the raw password with the stored hash

If authentication succeeds, `JWTService.generateToken()` returns a signed JWT.

### 3. Accessing Protected Endpoints

After login, the client sends the token like this:

```http
Authorization: Bearer <jwt-token>
```

`JwtFilter` intercepts the request before it reaches the controller.

It does the following:

- Reads the `Authorization` header
- Extracts the token
- Extracts the username from the token
- Loads the user from the database
- Validates the token signature and expiry
- Builds a `UsernamePasswordAuthenticationToken`
- Stores it in `SecurityContextHolder`

Once the security context is populated, Spring Security treats the request as authenticated.

## Spring Security Concepts Explained

### Authentication

Authentication answers the question: who are you?

In this project, authentication happens when the user logs in with username and password. Spring compares the provided password against the BCrypt hash in the database.

### Authorization

Authorization answers the question: what are you allowed to access?

`SecurityConfig` marks most routes as protected, while `/register` and `/login` are public. After authentication, the JWT gives the server a way to recognize the user on later requests.

### BCrypt Password Hashing

BCrypt is used because passwords should never be stored in plain text.

Important revision points:

- Hashing is one-way. You do not decrypt a BCrypt password.
- The same raw password can produce a different hash because BCrypt uses a salt.
- Verification works by hashing the candidate password and comparing it to the stored hash internally.
- The cost factor `12` controls how expensive the hash computation is.

In this project, BCrypt is used in two places:

- When saving a new user in `UserService.register()`
- When authenticating a login through `DaoAuthenticationProvider`

### `UserDetails` and `UserDetailsService`

Spring Security does not work directly with your JPA entity by default. It expects user information in the `UserDetails` contract.

`MyUserDetailsService` implements `UserDetailsService`, which means Spring can call it to load a user by username.

`UserPrincipal` implements `UserDetails` and adapts the `Users` entity into the format Spring Security expects.

This is the bridge between your database model and Spring Security.

### AuthenticationManager

`AuthenticationManager` is the component that performs authentication.

In this app it receives a `UsernamePasswordAuthenticationToken`, then delegates to the configured authentication provider.

You can think of it as the central authentication entry point used during login.

### DaoAuthenticationProvider

`DaoAuthenticationProvider` is the provider used here because the user data comes from a database.

It is configured with:

- `UserDetailsService` to fetch the user record
- `BCryptPasswordEncoder` to verify the password

### JWT

JWT stands for JSON Web Token.

It is a compact signed token that lets the server verify identity without storing session state for every request.

This project uses JWT for stateless authentication:

- The token contains the subject, which is the username
- It is signed with an HMAC key
- The server verifies the signature on every request
- The server also checks the expiration time

JWT is not encryption. The payload can be decoded. The security comes from the signature, which proves the token was created by the server and was not modified.

### Stateless Sessions

`SecurityConfig` sets the session policy to stateless:

```java
http.sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
```

That means the server does not rely on an HTTP session to remember the user between requests.

Instead, each request must bring its own proof of identity through the JWT.

### CSRF

CSRF protection is disabled in this app because the API is designed to be stateless and token-based.

That is common for pure REST APIs that rely on bearer tokens rather than cookies.

## Code Walkthrough

### Security Configuration

[`SecurityConfig`](src/main/java/com/vaidik/SpringSecEx/config/SecurityConfig.java) does the main security wiring:

- Disables CSRF
- Permits `/register` and `/login`
- Requires authentication for all other routes
- Enables HTTP basic support
- Sets the session policy to stateless
- Adds `JwtFilter` before `UsernamePasswordAuthenticationFilter`
- Registers `DaoAuthenticationProvider` with BCrypt and the custom user service

### JWT Filter

[`JwtFilter`](src/main/java/com/vaidik/SpringSecEx/config/JwtFilter.java) is the request interceptor.

This is the most important part of the JWT flow because it makes every authenticated request work without server-side session storage.

If the token is valid, the filter places an authenticated object into `SecurityContextHolder`. That is what Spring Security checks later when deciding whether access should be allowed.

### JWT Service

[`JWTService`](src/main/java/com/vaidik/SpringSecEx/service/JWTService.java) handles:

- Token generation
- Username extraction
- Expiry checks
- Signature verification

Important note for revision:

- The secret key is generated when the application starts.
- Because of that, tokens become invalid after a restart.
- That is fine for learning, but production apps usually load the JWT secret from configuration or a secrets manager.

### User Service

[`UserService`](src/main/java/com/vaidik/SpringSecEx/service/UserService.java) handles the business logic for register and login.

Registration hashes the password before saving.
Login authenticates the credentials and returns a JWT on success.

### User Details Service

[`MyUserDetailsService`](src/main/java/com/vaidik/SpringSecEx/service/MyUserDetailsService.java) looks up users from PostgreSQL and adapts them into a Spring Security user object.

If the username is not found, it throws `UsernameNotFoundException`, which is the expected Spring Security behavior.

## Endpoints

### Public

- `POST /register`
- `POST /login`

### Protected

- `GET /`
- `GET /students`
- `POST /students`
- `GET /csrf-token`

Protected routes require the JWT in the `Authorization` header.

## Example Usage

### Register a User

```http
POST /register
Content-Type: application/json

{
  "id": 1,
  "username": "vaidik",
  "password": "secret123"
}
```

The stored password will be a BCrypt hash, not `secret123`.

### Login

```http
POST /login
Content-Type: application/json

{
  "username": "vaidik",
  "password": "secret123"
}
```

Successful login returns a JWT string.

### Call a Protected API

```http
GET /students
Authorization: Bearer <jwt-token>
```

## Project Structure

```text
src/main/java/com/vaidik/SpringSecEx/
  config/        Security configuration and JWT filter
  controller/    REST endpoints
  model/         JPA entities and UserDetails adapter
  repo/          Database access layer
  service/       Authentication, JWT, and user lookup logic
```

## Configuration Notes

The current `application.properties` contains local database credentials and a Spring Security default user configuration.

For revision and for real projects, the better pattern is to keep secrets out of source control and use environment variables or external configuration.

Useful values in this app:

- PostgreSQL URL: `jdbc:postgresql://localhost:5432/Security`
- JPA entity: `Users`
- JWT validity: about 30 hours from issuance based on the current code

## Things To Remember For Revision

- Password hashing is not the same as encryption.
- JWT is used to avoid server-side session state.
- Spring Security looks for a `UserDetailsService` and `AuthenticationProvider` when authenticating database-backed users.
- A custom filter is needed so every request can be authenticated from the bearer token.
- The security context is what Spring uses to remember the current authenticated principal during request processing.
- If the JWT secret changes, existing tokens stop working.
- If the app restarts, tokens generated by this current implementation become invalid because the secret is regenerated on startup.

## Run The App

Use the Maven wrapper from the project root:

```bash
./mvnw spring-boot:run
```

## Validation

If you want to check the project builds after making changes, run:

```bash
./mvnw test
```
