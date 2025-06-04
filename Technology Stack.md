## Technology Stack

The BookPublisher project leverages a modern, layered architecture primarily built using .NET for the backend and React with TypeScript for the frontend. It incorporates cloud serverless functions and utilizes a relational database for data persistence.

### Core Technologies

*   **Backend:**
    *   **.NET 8 / C#:** The core language and framework for the backend API and Azure Functions. Provides a robust environment for building scalable applications.
    *   **ASP.NET Core:** Used to build the RESTful API, handling HTTP requests, routing, and middleware.
    *   **MediatR:** Implemented in the `Publisher.Application` layer (`backend/src/Publisher.Application/...`) following the CQRS (Command Query Responsibility Segregation) pattern for decoupling request handling logic. Commands and Queries are dispatched to respective handlers (`RegisterCommandValidator.cs`, `GetArtistByIdQueryHandler.cs`, etc.).
    *   **Entity Framework Core (EF Core):** An ORM (Object-Relational Mapper) used for interacting with the database, handling data access logic via Repositories (e.g., `ICoverRepository.cs`) and managing schema through migrations.
    *   **FluentValidation:** Used for defining and validating application commands and queries (`RegisterCommandValidator.cs`), ensuring data integrity before processing.
    *   **Authentication & Authorization:** Mechanisms likely built on ASP.NET Core Identity or JWTs, managed within the `Publisher.Application.Authentication` module (`LogoutCommandHandler.cs`, `RefreshTokenCommandHandler.cs`).
    *   **Azure Functions:** Serverless compute service used for specific tasks, potentially background processing or scheduled jobs, as indicated by the `AzureFunctions` directory (`HelloWorld.cs`, `host.json`).
*   **Frontend:**
    *   **React:** The JavaScript library for building the user interface.
    *   **TypeScript:** Adds static typing to JavaScript, improving code maintainability and catching errors early.
    *   **Next.js (Implied):** While not explicitly listed in the core tech files, the structure and use of modern React patterns often suggest Next.js for routing, server-side rendering/static generation, and API routes. *Self-correction: Stick strictly to the provided file list. Focus on React/TypeScript confirmed.*
    *   **Tailwind CSS:** A utility-first CSS framework used for styling components, indicated by the use of utility classes and common patterns found in `frontend/src/components/ui/separator.tsx` and `frontend/src/lib/utils.ts` (often contains Tailwind merge/class utilities).
    *   **Shadcn UI:** A collection of re-usable components built using Radix UI and styled with Tailwind CSS, commonly used alongside `components/ui` patterns.
    *   **Zustand:** A small, fast, and scalable bearbones state-management solution for React (implied by folder structures typically seen with Zustand). *Self-correction: The list didn't show `src/store/` but inferred common stacks. Let's rely only on direct evidence.* *Further check: The provided file list *does* show `frontend/src/store/...`. Okay, Zustand is confirmed.*
    *   **React Query / TanStack Query:** Used for fetching, caching, synchronizing, and updating server state (implied by `frontend/src/lib/react-query.ts`).
    *   **Zod:** A TypeScript-first schema declaration and validation library (implied by `frontend/src/lib/validators/...`).
*   **Database:**
    *   **Relational Database:** The persistence layer for the application data. While the specific type (e.g., PostgreSQL, SQL Server) isn't explicitly listed in the provided files, the use of EF Core and the repository pattern points to a relational database system.

### High-Level System Architecture

The system follows a typical web application architecture with a distinct frontend client, a backend API, and a database. Azure Functions serve specific serverless roles.

This diagram illustrates the main components and their interactions:
```mermaid
graph TD
    A(User) --> B["Frontend Application (React/TS)"]
    B --> C["Backend API (.NET/ASP.NET Core)"]
    C <--> D[(Relational Database)]
    E["Azure Functions (.NET)"] --> D
    B --> E
```
*Explanation:* Users interact with the Frontend application. The Frontend communicates with the Backend API for core business logic and data retrieval/modification. The Backend API persists and retrieves data from the Relational Database. Azure Functions can interact with the database for specific tasks and potentially be triggered by the Frontend or other services.

### Backend Architecture Pattern (CQRS/Layered)

The backend application structure suggests a layered architecture combined with the CQRS pattern.

This diagram outlines the flow within the backend:
```mermaid
graph LR
    A["API Controllers"] --> B["MediatR Dispatcher"]
    B --> C["Command Handlers"]
    B --> D["Query Handlers"]
    C --> E["Application Logic"]
    D --> E
    E --> F["Infrastructure (Repositories, Services)"]
    F <--> G[(Relational Database)]
```
*Explanation:* API Controllers receive requests and dispatch Commands (for state changes) or Queries (for data retrieval) via MediatR. Command and Query Handlers contain the specific business logic. These handlers interact with the Application Layer, which in turn uses the Infrastructure Layer (including Repositories and other services) to interact with the Database.

### Frontend Stack Details

The frontend utilizes a modern component-based approach with strong typing and robust data management.

```mermaid
graph TD
    A["App Root"] --> B["Page Components"]
    B --> C["UI Components (Shadcn/Tailwind)"]
    B --> D["Data Fetching (React Query)"]
    D --> E["API Service"]
    E --> F["Backend API"]
    B --> G["State Management (Zustand)"]
    G --> B
    B --> H["Validation (Zod)"]
```
*Explanation:* The application is structured into pages composed of UI components. Page components interact with the API Service using React Query for data fetching and caching. State management is handled by Zustand. Zod is used for validating data, typically forms or API responses.

### Key Libraries and Tools

*   **C#:** MediatR, FluentValidation, Entity Framework Core.
*   **TypeScript/React:** React Query (TanStack Query), Zustand, Zod, Tailwind CSS, Shadcn UI, potentially Radix UI (underpinning Shadcn).
*   **Azure:** Azure Functions.
*   **Development:** Git, GitHub (for version control and hosting).

This technology stack provides a solid foundation for building a maintainable, scalable, and performant application, leveraging the strengths of .NET for the backend, React/TypeScript for the frontend, and cloud services like Azure Functions.