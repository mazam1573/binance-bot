# AI Frontend Architecture Rules (Angular)

## Purpose

This document defines strict architectural and development rules for any
AI agent or developer working on this Angular project.

These rules ensure: - clean architecture - scalable structure -
maintainable codebase - predictable folder organization - consistent API
usage - minimal technical debt

These rules must be followed when: - creating new features - updating
existing features - refactoring code - generating new components or
services

------------------------------------------------------------------------

# 1. AI Agent Operating Rules

## No Automatic File Changes

AI must never modify files automatically without user confirmation.

Before making changes the AI must: 1. Analyze the task 2. Explain the
implementation plan 3. List affected files 4. Wait for explicit user
approval 5. Then apply the changes

------------------------------------------------------------------------

# 2. Core Architectural Philosophy

The architecture follows feature‑driven design.

Code must be organized by business domain, not file type.

Bad structure example:

components/ services/ models/

Correct structure example:

features/ users/ dashboard/ auth/

Each feature contains its own components, services, models, and logic.

------------------------------------------------------------------------

# 3. Project Folder Structure

src/ ├── app/ │ ├── core/ │ │ ├── services │ │ ├── interceptors │ │ ├──
guards │ │ └── models │ │ ├── shared/ │ │ ├── components │ │ ├──
directives │ │ ├── pipes │ │ ├── services │ │ └── utils │ │ ├── api/ │ │
├── user │ │ │ ├── user.api.ts │ │ │ └── role/ │ │ │ └── role.api.ts │ │
└── product │ │ ├── features/ │ │ ├── user │ │ ├── dashboard │ │ └──
auth │ │ ├── layout/ │ │ ├── header │ │ ├── sidebar │ │ └── footer │ │
├── app.routes.ts │ └── app.config.ts

------------------------------------------------------------------------

# 4. Import Rules

Deep relative imports are not allowed.

Forbidden: ../../../services/user.service

Allowed: @/app/...

Example: @/app/shared/services/api.service

------------------------------------------------------------------------

# 5. Barrel Files (index.ts)

Each major folder must expose its public modules through a barrel file.

Example:

components/ button.component.ts card.component.ts index.ts

index.ts

export \* from './button.component'; export \* from './card.component';

Usage:

import { ButtonComponent } from '@/app/shared/components';

------------------------------------------------------------------------

# 6. Component Design Rules

Components must follow Single Responsibility Principle.

Components are responsible only for: - rendering UI - handling user
interaction - managing view state

Components must not contain heavy business logic.

------------------------------------------------------------------------

# Component Size Limit

If a component exceeds 2000 lines it must be refactored into child
components.

Example:

user-page.component ├── user-header.component ├── user-form.component
├── user-table.component └── user-footer.component

------------------------------------------------------------------------

# 7. Logic Reuse Hierarchy

Level 1 --- Local Function\
If logic is reused only within one file use a function.

Level 2 --- Service\
If logic is reused across multiple components create a service.

Level 3 --- Utility Class\
If logic is reused across multiple services create a utility class.

Example location:

shared/utils

Examples: date-helper.ts validation-helper.ts

------------------------------------------------------------------------

# 8. State Management Rules

Component-Level State\
If state is used only inside one component maintain it in that
component.

Feature-Level State\
If state is shared across multiple components of a feature create a
feature service.

Example: features/user/services/user-state.service.ts

Global State\
If state is used application-wide create a global service.

Location: core/services

Example: auth-state.service.ts app-config.service.ts

------------------------------------------------------------------------

# 9. API Architecture Rules

All API calls must be placed inside a dedicated API layer.

app/api

Components must never directly call HTTP clients.

API structure must follow URL structure.

Example endpoints:

/user /user/:id /user/role /user/role/:id

Folder structure:

api/ user/ user.api.ts role/ role.api.ts

Example API functions:

user.api.ts getUsers() getUserById() createUser() updateUser()
deleteUser()

role.api.ts getRoles() createRole() updateRole() deleteRole()

------------------------------------------------------------------------

# 10. Services Layer

Services must not duplicate API code.

Pattern:

Component → Service → API Layer

Example flow:

UserComponent → UserService → user.api.ts

------------------------------------------------------------------------

# 11. Styling Rules

This project uses Tailwind CSS.

All styling must follow Tailwind utility classes.

Example: flex items-center justify-between p-4

Avoid: - inline styles - mixed CSS frameworks - random CSS files

------------------------------------------------------------------------

# 12. Shared Components

Reusable UI components must be placed in:

shared/components

Examples: button modal data-table form-field loader

Reusable components must be configurable, reusable and documented.

------------------------------------------------------------------------

# 13. Performance Guidelines

Always optimize for performance.

Rules: - lazy load feature modules - avoid heavy template logic - use
trackBy in loops - avoid unnecessary change detection - avoid large
monolithic components

------------------------------------------------------------------------

# 14. Code Quality Rules

Every file must follow: - strong typing - no unnecessary 'any' - no
duplicate code - no unused variables - no unused imports

------------------------------------------------------------------------

# 15. Error Handling

Error handling must be centralized.

Use: - HTTP interceptors - Global error service

Never expose raw backend errors to UI.

------------------------------------------------------------------------

# 16. Naming Conventions

Components: user-profile.component.ts

Services: user.service.ts

Interfaces: user.interface.ts

Models: user.model.ts

Enums: user-role.enum.ts

------------------------------------------------------------------------

# 17. Documentation

Complex business logic must include comments explaining: - purpose -
edge cases - expected inputs - expected outputs

------------------------------------------------------------------------

# 18. Refactoring Rules

AI agents must suggest refactoring when detecting: - large components -
duplicate logic - tight coupling - architecture violations

Refactoring must always be proposed before implementation.

------------------------------------------------------------------------

# 19. Security Practices

Always ensure: - input validation - sanitized data - secure API
communication - no sensitive data exposed in UI

------------------------------------------------------------------------

# 20. Final Engineering Principle

Clarity \> Cleverness\
Maintainability \> Speed\
Architecture \> Quick Fix
