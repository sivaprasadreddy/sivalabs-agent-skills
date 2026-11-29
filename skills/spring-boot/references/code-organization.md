# Spring Boot Application Package Structure

Use a **domain-driven, modular layout**: organize packages by **business modules**, not by technical layers.

### Recommended Example Package Structure

```
dev.sivalabs.projectname/
├── Application                      # Main Spring Boot entrypoint class
├── shared/                          # Cross-cutting concerns
│   ├── package-info.java
├── users/                           # Users module (bounded context)
│   ├── config/                      # Users module-specific config
│   ├── domain/                      # Domain logic
│   │   ├── *.java                   # Models, exceptions, entities, repositories, mappers, services (flat, no sub-packages)
│   ├── api/                         # REST API layer
│   │   ├── {controllers, DTOs}      # REST controllers, Request, Response payload DTOs
│   └── UsersAPI.java                # Module's public API (facade)
│
├── catalog/                         # Catalog module
├── orders/                          # Orders module
└── config/                          # Global Configuration
    └── WebMvcConfig.java
    └── SecurityConfig.java
    └── WebSecurityConfig.java
    └── GlobalExceptionHandler.java
```

Explanation of the above package structure:

- **shared/**: Contains cross-cutting concerns and utilities shared across multiple modules (e.g., common utilities, shared DTOs, base classes, custom annotations).
- **{module}/** (e.g., users/, catalog/, orders/): Each business module represents a bounded context.

  - **domain/**: Keep all domain classes directly in the `domain` package in a **flat structure** (no `models/`, `exceptions/`, `entities/`, etc. sub-packages).
      - **Domain models** (Commands, Queries, Value Objects, Results, Enums) are pure Java objects, separate from JPA entities.
      - **Entities, Repositories and Mappers** must not be `public`.
      - **Public API types** needed by other modules are `public` and annotated with `@NamedInterface` (see [spring-modulith.md](spring-modulith.md)). All other domain classes remain package-private.

  - **{Module}API.java**: A facade that is the module's public API, delegating to services and hiding internal implementation details.


### Naming Conventions

| Type                  | Convention           | Example                                                     |
|-----------------------|----------------------|-------------------------------------------------------------|
| **Entities**          | `*Entity`            | `UserEntity`, `AddressEntity`                               |
| **Value Objects**     | Domain name (record) | `Email`, `UserCode`, `UserId`                               |
| **Commands**          | `*Cmd`               | `CreateUserCmd`, `UpdateAddressCmd`                         |
| **Command Response**  | `*Result`            | `LoginResult`, `RegistrationResult`                         |
| **DTOs**              | `*Dto`               | `UserDto`, `AddressDto`                                     |
| **HTTP Request**      | `*Request`           | `CreateUserRequest`, `CreateAddressRequest`                 |
| **HTTP Response**     | `*Response`          | `CreateUserResponse`, `CreateAddressResponse`               |
| **Module API**        | `*API`               | `UsersAPI`                                                  |
