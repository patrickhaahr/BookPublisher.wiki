## Data Persistence & Infrastructure

The BookPublisher project utilizes a relational database for persistent storage, leveraging Entity Framework Core as the Object-Relational Mapper (ORM). The backend service is designed to be hosted in a cloud environment, with PostgreSQL as the chosen database system.

### Data Storage

The primary data store is a **PostgreSQL** database. PostgreSQL was likely chosen for its robustness, open-source nature, and strong support within the .NET ecosystem via Npgsql, the PostgreSQL data provider for .NET.

### Database Context and ORM

Entity Framework Core (EF Core) is used to interact with the database. The central component for database interaction is the `ApplicationDbContext`, located in `Publisher.Persistence/ApplicationDbContext.cs`. This context class inherits from `IdentityDbContext`, indicating it also manages user identity data alongside the project's domain entities (like `Artist`, `Book`, `Cover`, etc.).

The `ApplicationDbContext` contains `DbSet<TEntity>` properties for each aggregate root or entity that needs to be persisted. EF Core handles the mapping between C# entities and database tables, including relationships, data types, and constraints, based on configurations (likely via data annotations or Fluent API in `Publisher.Persistence/Configurations/`).

### Repository Pattern

The project implements the Repository pattern to abstract data access logic from the application and domain layers.
- **Interfaces:** Generic and specific repository interfaces (e.g., `ICoverRepository` in `backend/src/Publisher.Application/Interfaces/ICoverRepository.cs`) are defined in the `Publisher.Application` project. These interfaces define the contract for data operations required by the application logic.
- **Implementations:** Concrete implementations of these interfaces reside in the `Publisher.Persistence` project (likely within a `Repositories` subfolder, although not explicitly listed in the provided file names, this is a standard pattern). These implementations use the `ApplicationDbContext` and EF Core methods to perform actual database queries and updates.

### Database Migrations

Entity Framework Core Migrations are used to manage database schema evolution. The `Publisher.Persistence/Migrations/` directory contains migration files that track changes to the `ApplicationDbContext` model over time. These migrations allow for version-controlled updates to the database schema, enabling seamless deployment of database changes alongside application code updates.

### Infrastructure Overview

The core backend responsible for data persistence is an ASP.NET Core application. While the provided file list includes an `AzureFunctions` folder, suggesting potential use of serverless components, the primary data persistence logic is coupled with the main backend service connecting to the PostgreSQL database. This architecture suggests a deployment model where the backend service runs in a containerized environment, App Service, or VM in the cloud, alongside the managed PostgreSQL instance.

### Persistence Architecture Diagram

This diagram illustrates the high-level components involved in data persistence.

```mermaid
graph TD
    A["Backend Service (ASP.NET Core)"] --> P["Publisher.Persistence (EF Core)"]
    P --> DB[(PostgreSQL Database)]
    DB --> P
    A -- Uses --> P : Requests Data Operations
```

### Key Persistence Classes and Relationships

This class diagram shows the central `ApplicationDbContext` and its relationship with key domain entities it manages, alongside the general repository pattern.

```mermaid
classDiagram
    class ApplicationDbContext {
        +DbSet<Artist> Artists
        +DbSet<Book> Books
        +DbSet<Cover> Covers
        +Task<int> SaveChangesAsync(CancellationToken)
        +Database Database
    }
    class IRepository~T~ {
        <<interface>>
        +Task~T~ GetByIdAsync(guid id)
        +Task~List~ ListAllAsync()
        +Task~T~ AddAsync(T entity)
        +Task UpdateAsync(T entity)
        +Task DeleteAsync(T entity)
    }
    class Artist {
        +guid Id
        +string Name
        +string Bio
    }
    class Book {
        +guid Id
        +string Title
        +guid ArtistId
        +Artist Artist
        +List~Cover~ Covers
    }
    class Cover {
        +guid Id
        +string FileName
        +string BlobPath
        +guid BookId
        +Book Book
    }

    ApplicationDbContext "1" *-- "0..*" Artist : manages
    ApplicationDbContext "1" *-- "0..*" Book : manages
    ApplicationDbContext "1" *-- "0..*" Cover : manages

    Book "1" *-- "0..*" Cover : has
    Book "1" --> "1" Artist : written by

    IRepository <|-- ArtistRepository
    IRepository <|-- BookRepository
    IRepository <|-- CoverRepository
    Note right of ApplicationDbContext: Inherits from IdentityDbContext & handles Identity DbSets
```