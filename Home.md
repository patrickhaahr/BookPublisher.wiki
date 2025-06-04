# Home

# Overview

## Purpose and Scope

The BookPublisher project is a comprehensive web application designed for managing a collection of books and related entities such as authors, artists, and covers. It also provides functionality for user authentication and tracking user interactions with books. The system aims to provide a platform for curating and presenting book information, with separate administrative capabilities for managing the content.

The application comprises a decoupled frontend and backend structure. The backend, built using .NET Core, implements business logic, authentication, and data persistence [1]. The frontend, developed with `React` and `Vite`, provides a user interface for browsing content and interacting with the system [8].

## Core Features

*   ✅ **User Authentication and Authorization:** Secure user registration and login using JWT-based authentication, supporting different user roles [3]. Handled by dedicated commands/queries and handlers in the `Authentication` application layer [4].
*   ✅ **Book Management:** Full CRUD (Create, Read, Update, Delete) operations for book entities, including details like title, ISBN, publication date, and associated persons (authors, artists) [5]. Functionality exposed via the `BooksController` [19] and implemented through application commands and handlers [5].
*   ✅ **Author, Artist, and Cover Management:** Dedicated modules and APIs for managing authors, artists, and book covers, allowing association with books [20, 21, 22]. Logic resides in respective application command/query handlers and infrastructure repositories [6].
*   ✅ **User Book Interactions:** Tracking of user interactions with specific books, such as reading status or ratings [16]. Managed via dedicated commands, queries, and repositories [17].
*   ✅ **Administrative Capabilities:** Specific routes and functionalities are available for administrators to manage users and content entities [18].

## Relevant source files
backend/src/Publisher.Application/DependencyInjection.cs, backend/src/Publisher.Infrastructure/DependencyInjection.cs, backend/src/Publisher.Presentation/Program.cs, frontend/src/main.tsx, backend/src/Publisher.Domain/Entities/Book.cs, backend/src/Publisher.Infrastructure/AppDbContext.cs, frontend/src/routes/

## System Architecture

The project follows a layered architecture, roughly aligning with a Clean Architecture or Onion pattern on the backend, serving a separate frontend client. The backend handles API requests, applies business logic via application services (CQRS commands and queries), interacts with the database through repositories, and manages authentication. The frontend consumes the backend API to display data and handle user input. Data validation is incorporated into the application layer [12].

This diagram illustrates the high-level interaction between the main layers:

```mermaid
graph TD
    A[("Client UI (Browser)")] --> B["Presentation Layer (.NET Core API)"]
    B --> C["Application Layer (Business Logic, CQRS)"]
    C --> D["Infrastructure Layer (DB Access, Auth Impl)"]
    D --> E[(Database)]
    D --> F["Authentication Service"]
    C --> F
    B --> F
```

## Core Components

| Component             | Functionality and Interactions                                                                 | Key Files/References                     |
| :-------------------- | :--------------------------------------------------------------------------------------------- | :--------------------------------------- |
| **Presentation Layer** | Handles incoming HTTP requests, routes them to application layer commands/queries, manages API endpoints, global exception handling, and authorization [2, 24]. | `backend/src/Publisher.Presentation/Program.cs` [2], `backend/src/Publisher.Presentation/Controllers/` [3] |
| **Application Layer** | Contains core business logic using CQRS pattern (Commands, Queries, Handlers). Orchestrates domain entities and interacts with infrastructure interfaces. Includes validation [1]. | `backend/src/Publisher.Application/` [1], `backend/src/Publisher.Application/Behaviors/ValidationBehavior.cs` [12] |
| **Infrastructure Layer**| Implements interfaces defined in the application layer, handling database interactions (EF Core `DbContext`, Repositories), authentication services (JWT generation, password hashing), and external service integrations [13]. | `backend/src/Publisher.Infrastructure/` [13], `backend/src/Publisher.Infrastructure/AppDbContext.cs` [14] |
| **Domain Layer**      | Contains core business entities, value objects, and exceptions, representing the heart of the application's problem domain [7]. | `backend/src/Publisher.Domain/Entities/` [7], `backend/src/Publisher.Domain/Exceptions/` [15] |
| **Frontend UI**       | Built with `React`, provides the user interface, manages client-side state, handles user input, and communicates with the backend API [8]. | `frontend/src/main.tsx` [8], `frontend/src/components/` [8], `frontend/src/routes/` [8] |

## Data Model

The system models several key entities representing the publishing domain.

| Entity              | Key Properties (Inferred)       |
| :------------------ | :------------------------------ |
| **Book**            | id, title, isbn, publishDate    |
| **Author**          | id, personId, name              |
| **Artist**          | id, personId, name              |
| **User**            | id, email, firstName, lastName  |
| **UserBookInteraction** | id, userId, bookId, status, rating |
| **Cover**           | id, bookId, url, uploadDate     |
| **GenreEntity**     | id, name                        |
| **MediumEntity**    | id, name                        |

The primary data model definitions reside within the `backend/src/Publisher.Domain/Entities/` directory [7, 17].

## User Interface and Workflow

The main user journey typically involves authentication, browsing a list of books, viewing individual book details, and potentially recording personal interactions with a book if logged in. Administrative users have additional workflows for creating and managing content and users. The frontend routes handle the navigation for these workflows [8].

A simplified workflow for a user interacting with a book:

```mermaid
sequenceDiagram
    participant User
    participant Client as "Browser UI"
    participant BackendAPI as "Backend API (.NET)"
    participant BookService as "Book Service"
    participant InteractionService as "Interaction Service"
    participant Database as "Database"

    User->>Client: Navigates to Book List
    Client->>BackendAPI: GET /api/books [9]
    BackendAPI->>+BookService: GetBooksQuery()
    BookService->>Database: Query Book entities
    Database-->>BookService: Return Books
    BookService-->>-BackendAPI: Return Books
    BackendAPI-->>Client: Send Book List
    Client->>User: Displays Book List

    User->>Client: Selects a Book
    Client->>BackendAPI: GET /api/books/{bookId} [9]
    BackendAPI->>+BookService: GetBookByIdQuery({bookId})
    BookService->>Database: Query Book entity
    Database-->>BookService: Return Book
    BookService-->>-BackendAPI: Return Book
    BackendAPI-->>Client: Send Book Details
    Client->>User: Displays Book Details

    User->>Client: Records Interaction (e.g., Read, Rating)
    Client->>+BackendAPI: POST /api/userbookinteractions [23]
    BackendAPI->>+InteractionService: CreateUserBookInteractionCommand(...) [16]
    InteractionService->>Database: Save UserBookInteraction
    Database-->>InteractionService: Confirm Save
    InteractionService-->>-BackendAPI: Return Confirmation
    BackendAPI-->>-Client: Send Confirmation
    Client-->>User: Confirm Interaction Saved
```

## Data Flow

Data flows primarily from the `PostgreSQL` database, through the `Infrastructure` layer's repositories [6], into the `Application` layer's query handlers, is exposed via the `Presentation` layer's controllers [19], consumed by the `React` frontend's API clients [9], and finally rendered in the user interface. Write operations follow a similar reverse path from the UI through API controllers, application command handlers [5], and infrastructure repositories to the database.

```mermaid
graph LR
    User --> Frontend["Frontend (React)"]
    Frontend --> BackendAPI["Backend API (.NET Core)"]
    BackendAPI --> ApplicationLayer["Application Layer (Logic)"]
    ApplicationLayer --> InfrastructureLayer["Infrastructure Layer (Data Access)"]
    InfrastructureLayer --> Database[("Database (PostgreSQL)")]
    Database --> InfrastructureLayer
    InfrastructureLayer --> ApplicationLayer
    ApplicationLayer --> BackendAPI
    BackendAPI --> Frontend
    Frontend --> User
```

## Key Supporting Functions/Systems

*   🔎 **Validation:** Comprehensive input validation is implemented in the application layer using validators (likely `FluentValidation` based on file names) and a `ValidationBehavior` for CQRS requests [12]. Custom exceptions handle validation errors [15].
*   🔎 **Authentication Helpers:** The `Infrastructure` layer provides essential services like password hashing (`IPasswordHasher`) and JWT token generation (`IJwtTokenGenerator`) used by the authentication command handlers [13].

## Technology Stack

*   **Language:** `C#` (Backend), `TypeScript` / `JavaScript` (Frontend)
*   **Framework:** `ASP.NET Core` (Backend), `React` with `Vite` (Frontend)
*   **Database:** `PostgreSQL` (Implied by context, `AppDbContext` suggests EF Core) [14]
*   **Key Libraries:** `MediatR` (Inferred from CQRS pattern), `FluentValidation` (Inferred from Validators), `Entity Framework Core` (Backend ORM) [14], `React Router` (Frontend Routing, via TanStack Router), `Tailwind CSS` (Frontend Styling, via `components.json` setup).
*   **Authentication:** JWT (JSON Web Tokens), Password Hashing [13]

---

## References

[1]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Application/DependencyInjection.cs
[2]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Presentation/Program.cs
[3]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Presentation/Controllers/AuthController.cs
[4]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Application/Authentication/Commands/Register/RegisterCommandHandler.cs
[5]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Application/Books/Commands/CreateBook/CreateBookCommandHandler.cs
[6]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Infrastructure/Repositories/BookRepository.cs
[7]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Domain/Entities/Book.cs
[8]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/frontend/src/main.tsx
[9]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/frontend/src/api/books.ts
[10]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/frontend/src/routes/books/index.tsx
[11]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/frontend/src/hooks/useAuth.ts
[12]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Application/Behaviors/ValidationBehavior.cs
[13]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Infrastructure/Authentication/JwtTokenGenerator.cs
[14]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Infrastructure/AppDbContext.cs
[15]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Domain/Exceptions/ValidationException.cs
[16]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Application/UserBookInteractions/Commands/CreateUserBookInteraction/CreateUserBookInteractionCommandHandler.cs
[17]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Domain/Entities/UserBookInteraction.cs
[18]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Presentation/Controllers/UsersController.cs
[19]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Presentation/Controllers/BooksController.cs
[20]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Presentation/Controllers/AuthorsController.cs
[21]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Presentation/Controllers/ArtistsController.cs
[22]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Presentation/Controllers/CoversController.cs
[23]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Presentation/Controllers/UserBookInteractionsController.cs
[24]: https://github.com/patrickhaahr/BookPublisher/blob/e8d042d125280ce3f069d35e52b95f304b95671e/backend/src/Publisher.Presentation/Middleware/ExceptionHandlingMiddleware.cs