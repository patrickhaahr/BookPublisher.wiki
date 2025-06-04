## Core Business Logic (CQRS Pattern)

The backend of the BookPublisher project implements the Command Query Responsibility Segregation (CQRS) pattern to separate the concerns of handling commands (write operations) and queries (read operations). This separation leads to improved scalability, maintainability, and flexibility, allowing for independent optimization of read and write paths. The MediatR library is used to facilitate the dispatching of commands and queries to their respective handlers.

The core components of the CQRS implementation include:

*   **Commands:** Represent requests to change the state of the system. They are plain data objects carrying necessary information for the operation.
*   **Command Handlers:** Contain the business logic to execute a specific command, often involving data validation and interaction with the database (via repositories).
*   **Queries:** Represent requests to retrieve data from the system without causing any side effects. They are also plain data objects.
*   **Query Handlers:** Contain the logic to fetch data based on a specific query, typically interacting with the database (via repositories or potentially dedicated read models).
*   **MediatR:** Acts as an in-memory message bus, routing commands and queries to their corresponding handlers.
*   **Validation:** Utilizes FluentValidation to validate commands before they are processed by handlers, ensuring data integrity.
*   **Pipeline Behaviors:** MediatR's pipeline allows intercepting requests (commands/queries) for cross-cutting concerns like validation or logging.

### Architectural Flow

The overall flow involves API endpoints receiving requests, mapping them to commands or queries, sending them via MediatR, which then invokes the appropriate handler.

A high-level overview of the CQRS architecture is shown below:

```mermaid
```mermaid
graph TD
    API["API Endpoints"] --> Mediator["MediatR"];
    Mediator --> CommandHandler["Command Handler\n(Write Model)"];
    Mediator --> QueryHandler["Query Handler\n(Read Model)"];
    CommandHandler --> Database[(Database)];
    QueryHandler --> Database;
    CommandHandler --> EventBus((Event Bus/Messaging));
    QueryHandler --> ExternalService("External Service\n(e.g., Search Index)");

    note right of API: "Map HTTP Request\nto Command/Query"
    note right of CommandHandler: "Business Logic,\nState Change,\nEmit Events"
    note right of QueryHandler: "Data Retrieval,\nNo State Change"
    note left of Database: "Unified Database\n(can be separate)"
    note right of EventBus: "Optional: Domain Events"
    note right of ExternalService: "Optional: Optimized\nRead Model"
```
```

### Command Processing

When a write operation is requested (e.g., creating an artist, updating a book), the following steps occur:

1.  An API controller receives the request and creates a corresponding `Command` object (e.g., `CreateArtistCommand` - `backend/src/Publisher.Application/Artists/Commands/CreateArtist/CreateArtistCommand.cs`).
2.  The command is sent to the MediatR `ISender` (`_mediator.Send(command)`).
3.  MediatR routes the command through the configured pipeline behaviors.
4.  The `RequestValidationBehavior` (`backend/src/Publisher.Application/Common/Behaviors/RequestValidationBehavior.cs`) intercepts the command.
5.  If a validator exists for the command (e.g., `LoginCommandValidator` - `backend/src/Publisher.Application/Authentication/Commands/Login/LoginCommandValidator.cs`), FluentValidation is executed. If validation fails, an exception is thrown, and the process stops.
6.  If validation passes (or no validator exists), MediatR dispatches the command to its specific `IRequestHandler<TCommand, TResponse>` implementation (the Command Handler, e.g., `UpdateArtistCommandHandler` - `backend/src/Publisher.Application/Artists/Commands/UpdateArtist/UpdateArtistCommandHandler.cs`).
7.  The Command Handler executes the business logic, interacts with domain entities, and uses repositories (e.g., `IArtistRepository` - implied by handler usage) to persist changes to the database (`IApplicationDbContext` - `backend/src/Publisher.Application/Common/Interfaces/IApplicationDbContext.cs`).
8.  The handler returns a result (or void) back through MediatR and the pipeline to the API controller.

A sequence diagram illustrating command processing:

```mermaid
sequenceDiagram
    participant API as "API Controller"
    participant MediatR as MediatR
    participant ValidationBehavior as "Validation Behavior"
    participant CommandValidator as "Command Validator"
    participant CommandHandler as "Command Handler"
    participant Repository as Repository
    participant Database as Database

    API->>MediatR: Send(Command)
    activate MediatR
    MediatR->>ValidationBehavior: Handle(Command, next)
    activate ValidationBehavior
    ValidationBehavior->>CommandValidator: Validate(Command)
    activate CommandValidator

    alt Validation successful
        CommandValidator-->>ValidationBehavior: ValidationResult (Success)
        deactivate CommandValidator
        ValidationBehavior->>MediatR: next() - continue pipeline
        MediatR->>CommandHandler: Handle(Command)
        activate CommandHandler
        CommandHandler->>Repository: Call Repository Method(s)
        activate Repository
        Repository->>Database: Perform Write Operation(s)
        activate Database
        Database-->>Repository: Result/Acknowledgement
        deactivate Database
        Repository-->>CommandHandler: Data Access Result
        deactivate Repository
        CommandHandler-->>MediatR: Command Result
        deactivate CommandHandler
        MediatR-->>ValidationBehavior: Command Result
        deactivate MediatR
        ValidationBehavior-->>API: Command Result
        deactivate ValidationBehavior
    else Validation failed
        CommandValidator-->>ValidationBehavior: ValidationResult (Failure)
        deactivate CommandValidator
        ValidationBehavior--xMediatR: Throw ValidationException
        deactivate ValidationBehavior
        MediatR--xAPI: Throw ValidationException
        deactivate MediatR
    end
```

Examples of Commands and their Handlers:
*   `LoginCommand` (`backend/src/Publisher.Application/Authentication/Commands/Login/LoginCommand.cs`) handled by `LoginCommandHandler` (`backend/src/Publisher.Application/Authentication/Commands/Login/LoginCommandHandler.cs`).
*   `RegisterCommand` (`backend/src/Publisher.Application/Authentication/Commands/Register/RegisterCommand.cs`) handled by `RegisterCommandHandler` (`backend/src/Publisher.Application/Authentication/Commands/Register/RegisterCommandHandler.cs`).
*   `CreateArtistCommand` (`backend/src/Publisher.Application/Artists/Commands/CreateArtist/CreateArtistCommand.cs`) handled by `CreateArtistCommandHandler` (`backend/src/Publisher.Application/Artists/Commands/CreateArtist/CreateArtistCommandHandler.cs`).

### Query Processing

When a read operation is requested (e.g., getting a list of artists, retrieving a single artist by ID), the process is similar but uses Queries and Query Handlers:

1.  An API controller receives the request and creates a corresponding `Query` object (e.g., `GetArtistsListQuery` - `backend/src/Publisher.Application/Artists/Queries/GetArtistsList/GetArtistsListQuery.cs`).
2.  The query is sent to the MediatR `ISender` (`_mediator.Send(query)`).
3.  MediatR routes the query through pipeline behaviors (validation can apply to queries too, though often less critical than for commands).
4.  MediatR dispatches the query to its specific `IRequestHandler<TQuery, TResult>` implementation (the Query Handler, e.g., `GetArtistByIdQueryHandler` - `backend/src/Publisher.Application/Artists/Queries/GetArtistById/GetArtistByIdQueryHandler.cs`).
5.  The Query Handler executes logic to retrieve data, typically using repositories (e.g., `IArtistRepository`, `ICoverRepository` - `backend/src/Publisher.Application/Interfaces/ICoverRepository.cs`). Read operations often involve projecting data into DTOs (Data Transfer Objects) or view models optimized for the read purpose.
6.  The handler returns the data result back through MediatR and the pipeline to the API controller.

A sequence diagram illustrating query processing:

```mermaid
sequenceDiagram
    participant API as "API Controller"
    participant MediatR as MediatR
    participant QueryHandler as "Query Handler"
    participant Repository as Repository
    participant Database as Database

    API->>MediatR: Send(Query)
    activate MediatR
    MediatR->>QueryHandler: Handle(Query)
    activate QueryHandler
    QueryHandler->>Repository: Call Repository Method(s)
    activate Repository
    Repository->>Database: Perform Read Operation(s)
    activate Database
    Database-->>Repository: Raw Data
    deactivate Database
    Repository-->>QueryHandler: Raw Data
    deactivate Repository
    QueryHandler-->>MediatR: Processed Data (e.g., DTOs)
    deactivate QueryHandler
    MediatR-->>API: Data Result
    deactivate MediatR
```

Examples of Queries and their Handlers:
*   `GetArtistsListQuery` (`backend/src/Publisher.Application/Artists/Queries/GetArtistsList/GetArtistsListQuery.cs`) handled by `GetArtistsListQueryHandler` (`backend/src/Publisher.Application/Artists/Queries/GetArtistsList/GetArtistsListQueryHandler.cs`).
*   `GetArtistByIdQuery` (`backend/src/Publisher.Application/Artists/Queries/GetArtistById/GetArtistByIdQuery.cs`) handled by `GetArtistByIdQueryHandler` (`backend/src/Publisher.Application/Artists/Queries/GetArtistById/GetArtistByIdQueryHandler.cs`).
*   `GetAuthorByIdQuery` (implied by `backend/src/Publisher.Application/Authors/Queries/GetAuthorById/GetAuthorByIdQueryHandler.cs`) handled by `GetAuthorByIdQueryHandler`.

### Validation Integration

Validation is handled using FluentValidation. Validators are created for specific commands and queries (e.g., `RegisterCommandValidator.cs` - `backend/src/Publisher.Application/Authentication/Commands/Register/RegisterCommandValidator.cs`). These validators are automatically discovered and integrated into the MediatR pipeline via the `RequestValidationBehavior`. This ensures that incoming commands/queries are validated before they reach the core business logic in the handlers.
The `ConfigureServices.cs` file in the Application layer likely registers MediatR, its handlers, and the validation behavior.

### Repositories and Data Access

Repositories (like `ICoverRepository.cs`) abstract the data access logic. They are interfaces defined in the Application layer and implemented in the Infrastructure layer. Command Handlers use repositories to save or modify data, while Query Handlers use them to retrieve data. This separation keeps the handlers focused on business logic and decouples them from the specifics of the database technology. The `IApplicationDbContext` interface (`backend/src/Publisher.Application/Common/Interfaces/IApplicationDbContext.cs`) represents the database context used by the repositories.