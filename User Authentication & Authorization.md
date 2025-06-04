## User Authentication & Authorization

The BookPublisher project implements a robust user authentication and authorization system utilizing ASP.NET Core Identity, JWT Bearer tokens, and refresh tokens.

### Authentication Mechanism

The core authentication mechanism relies on:

1.  **ASP.NET Core Identity:** Manages users, passwords, roles, and claims. The custom `ApplicationUser` class (`backend/src/Publisher.Infrastructure/Identity/ApplicationUser.cs`) extends the default `IdentityUser`.
2.  **JWT Bearer Authentication:** Used to authenticate API requests after a successful login. An access token (JWT) is issued containing claims about the user and their roles.
3.  **Refresh Tokens:** Provides a mechanism to obtain new access tokens without requiring the user to re-enter credentials, improving user experience and allowing for shorter-lived access tokens.

The authentication process is primarily handled by the `AuthenticationController` (`backend/src/Publisher.Api/Controllers/AuthenticationController.cs`) and the corresponding command handlers in the Application layer (`backend/src/Publisher.Application/Authentication/Commands/`).

### Registration

New users can register by providing necessary details.
The registration process involves:
1.  The client sends a registration request to the `AuthenticationController`.
2.  The controller sends a `RegisterCommand` (`backend/src/Publisher.Application/Authentication/Commands/Register/RegisterCommand.cs`) to the Application layer.
3.  `RegisterCommandHandler` (`backend/src/Publisher.Application/Authentication/Commands/Register/RegisterCommandHandler.cs`) validates the request using `RegisterCommandValidator` (`backend/src/Publisher.Application/Authentication/Commands/Register/RegisterCommandValidator.cs`).
4.  The handler utilizes the `IAuthenticationService` (`backend/src/Publisher.Application/Common/Interfaces/IAuthenticationService.cs`) implementation (`backend/src/Publisher.Infrastructure/Identity/AuthenticationService.cs`) to create the user via ASP.NET Core Identity.
5.  Upon successful creation, a default role (e.g., "User" as defined in `backend/src/Publisher.Domain/Constants/Roles.cs`) is typically assigned.

### Login

Users authenticate by providing their email and password.
The login flow is handled as follows:
1.  The client sends login credentials to the `AuthenticationController`.
2.  The controller dispatches a `LoginCommand` (`backend/src/Publisher.Application/Authentication/Commands/Login/LoginCommand.cs`).
3.  `LoginCommandHandler` (`backend/src/Publisher.Application/Authentication/Commands/Login/LoginCommandHandler.cs`) processes the command.
4.  It calls the `IAuthenticationService` to validate the user's credentials against ASP.NET Core Identity.
5.  If valid, the service generates a JWT access token and a refresh token. Claims, including roles (`backend/src/Publisher.Domain/Constants/Roles.cs`), are added to the access token.
6.  The refresh token is stored securely (e.g., in the database associated with the user, managed by `ApplicationUser`).
7.  The access token and refresh token are returned to the client.

The following sequence diagram illustrates the login process:

```mermaid
sequenceDiagram
    participant User
    participant "Frontend UI" as UI
    participant "Authentication Controller" as API
    participant "Application Layer (CQRS)" as App
    participant "Infrastructure (Identity)" as Infra
    participant "Database (Identity DB)" as DB

    User->>UI: Enter Credentials
    activate UI
    UI->>API: POST /api/Authentication/login
    activate API
    API->>App: Send LoginCommand
    activate App
    App->>Infra: Authenticate User(email, password)
    activate Infra
    Infra->>DB: Query User and Validate Password
    activate DB
    DB-->>Infra: User Validation Result
    deactivate DB

    alt Successful Authentication
        Infra->>Infra: Generate JWT Access Token<br/>and Refresh Token
        Infra->>DB: Store Refresh Token for User
        activate DB
        DB-->>Infra: Token Storage Result
        deactivate DB
        Infra-->>App: Tokens (Access, Refresh)
        deactivate Infra
        App-->>API: Tokens
        deactivate App
        API-->>UI: 200 OK<br/>{ AccessToken, RefreshToken }
        deactivate API
        UI->>UI: Store Tokens (e.g., Local Storage)
        UI-->>User: Login Successful
        deactivate UI
    else Failed Authentication
        Infra-->>App: Authentication Failed
        deactivate Infra
        App-->>API: Authentication Failed
        deactivate App
        API-->>UI: 401 Unauthorized or 400 Bad Request
        deactivate API
        UI-->>User: Login Failed
        deactivate UI
    end
```

### Token Handling and Refresh

After logging in, the client includes the JWT access token in the `Authorization: Bearer <token>` header for subsequent protected API requests. The backend middleware validates this token.

When the access token expires, the client can use the refresh token to obtain a new access token and a new refresh token without requiring the user to log in again.
This process is handled by the `RefreshTokenCommand` (`backend/src/Publisher.Application/Authentication/Commands/RefreshToken/RefreshTokenCommand.cs`) and `RefreshTokenCommandHandler` (`backend/src/Publisher.Application/Authentication/Commands/RefreshToken/RefreshTokenCommandHandler.cs`). The handler validates the provided refresh token against the stored token for the user. If valid, it revokes the old refresh token, generates new access and refresh tokens, updates the stored refresh token in the database, and returns the new pair to the client.

### Logout

The logout process (`backend/src/Publisher.Application/Authentication/Commands/Logout/LogoutCommandHandler.cs`) typically involves invalidating the stored refresh token associated with the user. This prevents the old refresh token from being used to obtain new access tokens. The client is responsible for discarding the access token and refresh token it holds.

### Authorization

Authorization in the project is primarily managed using roles and the `[Authorize]` attribute provided by ASP.NET Core.

1.  **Roles:** Defined in `backend/src/Publisher.Domain/Constants/Roles.cs`. Examples might include "User", "Admin", "Publisher", etc.
2.  **`[Authorize]` Attribute:** Applied to controllers or individual action methods (`backend/src/Publisher.Api/Controllers/`).
    *   `[Authorize]` without parameters requires the user to be authenticated (have a valid token).
    *   `[Authorize(Roles = "Admin")]` requires the authenticated user to also have the "Admin" role.
    *   `[Authorize(Roles = "Publisher,Admin")]` requires the authenticated user to have either the "Publisher" or "Admin" role.

The framework's authorization middleware checks the user's claims (derived from the access token) against the requirements specified by the `[Authorize]` attribute before allowing access to the requested resource.

User identity information for the currently authenticated user can often be accessed via `HttpContext.User` or a service like `IUser` (`backend/src/Publisher.Application/Common/Interfaces/IUser.cs`), which typically wraps `HttpContext.User` to provide access to properties like `Id` and `IsInRole`.