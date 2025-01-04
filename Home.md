# WhisperNetDB Wiki

![Test Status](https://github.com/skizzy-create/WhisperNetDB/actions/workflows/test.yml/badge.svg)

Welcome to the WhisperNetDB wiki! This documentation will guide you in understanding, setting up, and using WhisperNetDB effectively.

---

## Table of Contents
- [Overview](#overview)
- [Getting Started](#getting-started)
- [Architecture](#architecture)
- [API Reference](#api-reference)
- [Database Operations](#database-operations)
- [Authentication](#authentication)
- [Error Handling](#error-handling)
- [Best Practices](#best-practices)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

WhisperNetDB is a TypeScript-based backend service that offers user and room management with secure authentication. It includes modern features like JWT tokens and schema validation using Zod.

### Key Features
- User and Room Management
- JWT-based Authentication
- Secure Password Handling
- Stream-based Data Operations
- Schema Validation using Zod

---

## Getting Started

### Prerequisites
- Node.js (Latest LTS version recommended)
- TypeScript
- npm or yarn

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/Skizzy-create/WhisperNetDB.git
   cd WhisperNetDB
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the root directory:
   ```env
   TOKEN_SECRET=your_secret_key_here
   PORT=8080
   ```

4. Start the server:
   ```bash
   npm start
   ```

---

## Architecture

### Project Structure
```
src/
├── auth/               # Authentication middleware and logic
├── database/           # Database operations for users and rooms
├── middlewares/        # Schema validation middlewares
├── routes/             # API route definitions
├── schemas/            # Data validation schemas
├── util/               # Helper utilities
└── server.ts           # Main application entry
```

### High-Level Architecture Diagram
#### Flowchart: **Server Operations**
```mermaid
flowchart TD
    Server[("server.ts\nEntry Point")] -- Initialize --> Express["Express App\n(PORT 8080)"]
    Express -- Create --> UserDB["userDatabase Class"] & RoomDB["roomDatabase Class"]
    Express -- Mount Routes --> ApiRoutes["/api/v1 Routes"]
    ApiRoutes -- Handle --> UserRoutes["/users Routes"] & RoomRoutes["/rooms Routes"]
    Auth[("Authentication\nauthOps.ts")] -- Verify --> Token{"JWT Token\nVerification"}
    Auth -- Generate --> NewToken["Generate New\nJWT Token"]
    UserRoutes -- POST /register --> ValidateSignup["Validate User\nSignup Data"]
    ValidateSignup -- Valid --> CreateUser["userDB.createUser()"]
    CreateUser -- Success --> NewToken
    CreateUser -- Log --> UserFile[("users.json")]
    UserRoutes -- POST /login --> ValidateLogin["Validate User\nLogin Data"]
    ValidateLogin -- Valid --> LoginUser["userDB.loginUser()"]
    LoginUser -- Success --> NewToken
    LoginUser -- Verify --> Hash["Compare Password\nHash"]
    UserDB -- Reference --> RoomDB
    RoomDB -- Manage --> Rooms[("rooms.json")]
    RoomRoutes -- Add User --> AddToRoom["roomDB.addUserToRoom()"]
    AddToRoom -- Check --> RoomExists["roomDB.roomExists()"]
    AddToRoom -- Update --> Rooms
    RoomRoutes -- Remove User --> RemoveFromRoom["roomDB.removeUserFromRoom()"]
    RemoveFromRoom -- Update --> Rooms
    UserDB -- Manage --> UserRooms["User Room\nMembership"]
    UserRooms -- Add/Replace --> AddOrReplaceRoom["addOrReplaceRoomForUser()"]
    UserRooms -- Remove --> RemoveFromRooms["removeUserFromAllRooms()"]
    UserDB -- Write --> UserFile
    RoomDB -- Write --> Rooms
```

#### Flowchart: **Authentication**
```mermaid
flowchart TD
    subgraph Server["Server Layer"]
        A[Express Server] --> B{API Routes}
        B --> C["/api/v1/user"]
        B --> D["/api/v1"]
        B --> E["Other Routes"]
    end

    subgraph Authentication["Authentication Layer"]
        F[authenticateToken Middleware] -->|Verify Token| G[JWT Verification]
        G -->|Valid| H[Next Middleware]
        G -->|Invalid| I[401 Unauthorized]
        
        J[Auth Operations] -->|Generate Token| K[JWT Token]
        J -->|Hash Password| L[Bcrypt Hash]
        J -->|Compare Password| M[Password Verification]
    end

    subgraph UserManagement["User Management"]
        N[User Schema Validation] -->|Validate| O[Sign Up Schema]
        N -->|Validate| P[Login Schema]
        
        Q[User Routes] -->|POST| R["/register"]
        Q -->|POST| S["/login"]
        
        R -->|Create User| T[User Database]
        S -->|Authenticate| T
    end

    subgraph Database["Database Layer"]
        T -->|Store| U[User Records]
        T -->|Query| V[Find User]
        T -->|Update| W[Modify User]
        T -->|Delete| X[Remove User]
        
        Y[Room Database] -->|Create| Z[Room Records]
        Y -->|Query| AA[Find Room]
        Y -->|Update| AB[Modify Room]
        Y -->|Delete| AC[Remove Room]
    end

    %% Connections between components
    C -->|Use| F
    R -->|Use| N
    S -->|Use| N
    R -->|Use| J
    S -->|Use| J
    
    %% Database Operations Flow
    T -->|Return| AD[User Object]
    Y -->|Return| AE[Room Object]
    
    %% Error Handling
    subgraph ErrorHandling["Error Handling"]
        AF[Error Middleware] -->|Catch| AG[Validation Errors]
        AF -->|Catch| AH[Auth Errors]
        AF -->|Catch| AI[Database Errors]
        AF -->|Return| AJ[Error Response]
    end
    
    %% Testing Flow
    subgraph Testing["Test Suite"]
        AK[Jest Tests] -->|Test| AL[Auth Tests]
        AK -->|Test| AM[Route Tests]
        AK -->|Test| AN[Database Tests]
        AK -->|Test| AO[Schema Tests]
    end

    style Server fill:#e1f5fe,stroke:#01579b
    style Authentication fill:#fff3e0,stroke:#ff6f00
    style UserManagement fill:#f1f8e9,stroke:#33691e
    style Database fill:#fce4ec,stroke:#880e4f
    style ErrorHandling fill:#ffebee,stroke:#b71c1c
    style Testing fill:#f3e5f5,stroke:#4a148c
```

---

## API Reference

### User Endpoints
#### Register User
```http
POST /api/v1/user/register
```
**Request Body:**
```json
{
  "username": "string",
  "password": "string",
  "dateOfJoining": "Date",
  "RoomId": "string[]"
}
```

#### Login User
```http
POST /api/v1/user/login
```
**Request Body:**
```json
{
  "username": "string",
  "password": "string"
}
```

---

## Database Operations

### User Database
- **createUser**: Creates a new user
- **loginUser**: Authenticates a user
- **findOne**: Finds a user by criteria
- **findAll**: Lists all users
- **updateUser**: Updates user details
- **deleteUser**: Deletes a user

---

## Authentication

WhisperNetDB uses JWT (JSON Web Tokens) for secure access.

- **Token Generation**: Issued on login/registration
- **Token Verification**: Middleware checks validity
- **Password Hashing**: Uses bcrypt for security

---

## Error Handling

### Error Types
1. Validation Errors
2. Authentication Errors
3. Database Errors
4. API Errors

### Common Error Responses
- 400: Bad Request
- 401: Unauthorized
- 500: Internal Server Error

---

## Best Practices

- **Security**: Use `.env` for secrets
- **Testing**: Validate all APIs
- **Code Style**: Follow TypeScript conventions

---

## Contributing

Contributions are welcome! Please fork the repository, create a feature branch, and submit a pull request.

---

## License

MIT License. See the LICENSE file for details.