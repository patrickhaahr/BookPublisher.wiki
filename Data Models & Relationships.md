## Data Models & Relationships

The data models in the BookPublisher project represent the core business entities and their interactions within the system. These models define the structure of the data persisted and manipulated by the application's business logic. While the exact implementation details (like specific database columns, data types, and ORM configurations) are typically handled within the Infrastructure layer, the conceptual models and their relationships are central to the Domain and Application layers.

The primary entities identified within the system context include:

*   **Publisher**: Represents the publishing house responsible for publishing books. Key attributes likely include a unique identifier and the publisher's name.
*   **Book**: Represents a published work. Key attributes include a unique identifier, title, ISBN, publication date, and relationships to its publisher, authors, and cover art.
*   **Author**: Represents an individual who writes book content. Key attributes include a unique identifier and the author's name.
*   **Artist**: Represents an individual who creates visual art, specifically cover images for books in this context. Key attributes include a unique identifier and the artist's name.
*   **Cover**: Represents the artwork associated with a specific book edition. Key attributes include a unique identifier, a reference to the image file or URL, and a relationship to the book it belongs to and the artist who created it.
*   **User**: Represents a system user primarily for authentication and authorization purposes. Key attributes include a unique identifier, username, email, and password hash. This entity is typically managed separately for security concerns and might not be directly linked to the core publishing entities in the domain model.

These entities are related through various associations:

*   A **Publisher** can publish multiple **Books**. (One-to-Many)
*   A **Book** can be written by one or more **Authors**, and an **Author** can write multiple **Books**. (Many-to-Many)
*   A **Book** has a single primary **Cover** art associated with it in this simplified model. (One-to-One)
*   An **Artist** can create artwork for multiple **Covers**. (One-to-Many)

The following diagram illustrates the key data models and their relationships:

```mermaid
classDiagram
    class Publisher {
        +int Id
        +string Name
    }
    class Book {
        +int Id
        +string Title
        +string ISBN
        +DateTime PublicationDate
    }
    class Author {
        +int Id
        +string Name
    }
    class Artist {
        +int Id
        +string Name
    }
    class Cover {
        +int Id
        +string ImageUrl
    }
    class User {
        +int Id
        +string Username
        +string Email
        +string PasswordHash
    }

    Publisher "1" -- "*" Book : publishes
    Author "*" -- "*" Book : writes
    Artist "1" -- "*" Cover : creates
    Book "1" -- "1" Cover : has

    note right of User : "Authentication/Identity entity"
    note "User is for authentication and access control, \n not directly linked to core publishing entities \n in this diagram."
```

These models form the foundation for the application's repositories (`ICoverRepository.cs`, inferred `IPublisherRepository.cs`, `IBookRepository.cs`, `IAuthorRepository.cs`, etc.) and are used throughout the Application layer in commands and queries (e.g., `GetArtistByIdQueryHandler.cs`, `UpdateArtistCommandHandler.cs`). The specific structure and implementation details of these models, including persistence configuration and database mapping, are managed within the Infrastructure layer of the project's architecture. The `User` entity, as seen in authentication-related files like `RegisterCommandValidator.cs`, `LogoutCommandHandler.cs`, and `RefreshTokenCommandHandler.cs`, is handled separately, typically within an Identity/Authentication module.