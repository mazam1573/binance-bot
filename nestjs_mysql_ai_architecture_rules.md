# AI Backend Architecture Rules (NestJS + MySQL)

## Purpose

This document defines strict backend architectural and development rules
for any AI agent or developer working on this NestJS project.

These rules ensure:

-   scalable backend architecture
-   maintainable services
-   predictable module structure
-   consistent database access
-   clean separation of concerns
-   minimal technical debt

These rules must be followed when:

-   creating new modules
-   updating existing functionality
-   creating new APIs
-   modifying database logic
-   refactoring backend code

------------------------------------------------------------------------

# 1. AI Agent Operating Rules

## No Automatic File Changes

AI agents must **never modify backend files automatically**.

Before applying any change the AI must:

1.  Analyze the request
2.  Explain the implementation plan
3.  List files that will be affected
4.  Wait for explicit user approval
5.  Only then apply the changes

This prevents architecture corruption.

------------------------------------------------------------------------

# 2. Core Backend Philosophy

The architecture follows **Domain / Business Driven Design**.

Code must be organized by **business domain**, not by file type.

Bad structure example:

controllers/ services/ entities/

Correct structure:

modules/ user/ auth/ orders/

Each module contains its own:

-   controller
-   service
-   repository
-   dto
-   entities

------------------------------------------------------------------------

# 3. Project Folder Structure

src/

├── core/ │ ├── database │ ├── interceptors │ ├── filters │ ├── guards │
└── middleware │ ├── common/ │ ├── utils │ ├── helpers │ ├── constants │
└── decorators │ ├── modules/ │ │ ├── user/ │ │ ├── controller │ │ ├──
service │ │ ├── repository │ │ ├── dto │ │ ├── entity │ │ └──
user.module.ts │ │ ├── auth/ │ │ ├── controller │ │ ├── service │ │ ├──
dto │ │ └── auth.module.ts │ ├── config/ │ ├── database.config.ts │ ├──
app.config.ts │ ├── main.ts └── app.module.ts

------------------------------------------------------------------------

# 4. Module Rules

Every business feature must be implemented as a **module**.

Example:

/modules/user

Must contain:

-   controller
-   service
-   dto
-   entity
-   repository

Modules must not depend directly on other modules unless through
services.

------------------------------------------------------------------------

# 5. Controller Rules

Controllers are responsible only for:

-   receiving requests
-   validating inputs
-   calling services
-   returning responses

Controllers must **never contain business logic**.

Example:

UserController → UserService

------------------------------------------------------------------------

# 6. Service Layer

Services contain the **business logic of the application**.

Responsibilities:

-   business rules
-   orchestrating repositories
-   coordinating multiple modules
-   transforming data

Services must never directly communicate with database drivers.

They must go through a **repository layer**.

------------------------------------------------------------------------

# 7. Repository Layer

Repositories are responsible for:

-   database queries
-   data persistence
-   retrieving entities

All database interaction must be isolated here.

Example:

UserService → UserRepository → MySQL

------------------------------------------------------------------------

# 8. Database Rules (MySQL)

This project uses MySQL as the database.

Database interaction must follow these rules:

-   No raw queries in controllers
-   No raw queries in services unless unavoidable
-   Prefer ORM repository pattern
-   Entities must represent database tables

Example entity:

UserEntity

Represents:

users table

------------------------------------------------------------------------

# 9. DTO Rules

DTOs (Data Transfer Objects) must be used for:

-   request validation
-   request structure
-   response shaping

Example:

create-user.dto.ts update-user.dto.ts

Use validation decorators where applicable.

------------------------------------------------------------------------

# 10. Entity Rules

Entities represent database tables.

Example:

UserEntity

Must contain:

-   primary key
-   columns
-   relations

Entities must not contain business logic.

------------------------------------------------------------------------

# 11. Shared Utilities

Reusable utilities must be placed inside:

common/utils

Examples:

date-helper.ts validation-helper.ts pagination-helper.ts

------------------------------------------------------------------------

# 12. Helper Classes

If multiple services share the same logic, create helper classes.

Location:

common/helpers

Example:

password.helper.ts token.helper.ts

------------------------------------------------------------------------

# 13. Configuration

All environment configuration must be centralized.

Location:

config/

Examples:

database.config.ts app.config.ts

Environment variables must never be hardcoded.

------------------------------------------------------------------------

# 14. Error Handling

Errors must be centralized using:

-   Exception Filters
-   Global Interceptors

Never return raw database errors to the client.

------------------------------------------------------------------------

# 15. Authentication and Authorization

Authentication logic must exist in:

modules/auth

Use:

-   Guards
-   JWT strategy
-   role based access

Authorization must never be implemented inside controllers.

------------------------------------------------------------------------

# 16. API Response Structure

All API responses must follow a consistent structure.

Example:

{ success: true, data: {}, message: "" }

For errors:

{ success: false, message: "Error message" }

------------------------------------------------------------------------

# 17. Naming Conventions

Controllers:

user.controller.ts

Services:

user.service.ts

Repositories:

user.repository.ts

Entities:

user.entity.ts

DTOs:

create-user.dto.ts

------------------------------------------------------------------------

# 18. Performance Guidelines

Always consider performance.

Rules:

-   avoid unnecessary joins
-   paginate large queries
-   avoid loading unnecessary relations
-   use indexes when required

------------------------------------------------------------------------

# 19. Security Rules

Always ensure:

-   request validation
-   sanitized inputs
-   secure password hashing
-   secure JWT tokens
-   no sensitive data in responses

------------------------------------------------------------------------

# 20. Refactoring Rules

AI agents must propose refactoring when detecting:

-   large services
-   duplicated queries
-   tightly coupled modules
-   business logic in controllers

Refactoring must always be proposed before implementation.

------------------------------------------------------------------------

# 21. Logging

Use centralized logging service.

Logs must include:

-   request logs
-   error logs
-   important business actions

Never log sensitive data.

------------------------------------------------------------------------

# 22. Final Engineering Principle

Clarity \> Cleverness Maintainability \> Speed Architecture \> Quick Fix

A well structured backend prevents years of technical debt.
