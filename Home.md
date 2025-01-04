# WhisperNetDB Wiki
![Test Status](https://github.com/skizzy-create/WhisperNetDB/actions/workflows/test.yml/badge.svg)

Welcome to the WhisperNetDB wiki! This documentation will help you understand, set up, and use WhisperNetDB effectively.

## Table of Contents
- [Overview](#overview)
- [Getting Started](#getting-started)
- [Architecture](#architecture)
- [API Reference](#api-reference)
- [Database Operations](#database-operations)
- [Authentication](#authentication)
- [Error Handling](#error-handling)

## Overview

WhisperNetDB is a TypeScript-based backend service that provides user management, room management, and authentication capabilities. It's built using Express.js and implements secure user authentication using JWT tokens.

### Key Features
- User management system with CRUD operations
- Room creation and management
- JWT-based authentication
- Stream-based data handling
- Zod schema validation
- Secure password hashing

## Getting Started

### Prerequisites
- Node.js (latest LTS version recommended)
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

## Architecture

### Project Structure
```
src/
├── auth/
│   ├── auth.ts         # Authentication middleware
│   └── authOps.ts      # Authentication operations
├── database/
│   ├── userDB.ts       # User database operations
│   └── roomDB.ts       # Room database operations
├── middlewares/
│   └── usersSchemaValidators.ts
├── routes/
│   ├── index.ts
│   └── userRoutes.ts
├── schemas/
│   └── userSchema.ts
├── util/
│   └── generateUID.ts
└── server.ts           # Main application entry
```

### Where everything lives
```
WhisperNetDB/
├── 🔐 auth/           # The Security Department
├── 💾 database/       # Where Whispers are Preserved
├── 🔍 middlewares/    # The Quality Control Office
├── 🛣️ routes/         # The Traffic Control Center
├── 📝 schemas/        # The Rule Book
├── 🛠️ util/           # The Swiss Army Knife
└── 🎯 server.ts       # The Grand Central Station
```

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

## Database Operations

### User Database

The `userDatabase` class provides the following operations:

#### User Management Methods
- `createUser(username, password, dateOfJoining, RoomId)`: Creates a new user
- `loginUser(username, password)`: Authenticates a user
- `findOne(criteria)`: Finds a single user based on criteria
- `findAll(criteria)`: Finds all users matching criteria
- `updateUser(uid, updatedUser)`: Updates user information
- `deleteUser(uid)`: Deletes a user
- `listAllUsers()`: Returns all users

### Room Database

The `roomDatabase` class handles room operations:

#### Room Management Methods
- `createRoomId(ROOMNAME)`: Creates a new room with a unique ID
- `generateRoomId()`: Generates a unique room identifier
- `checkDuplicateRoom(ROOMID, ROOMNAME)`: Checks for existing rooms

## Authentication

WhisperNetDB uses JWT (JSON Web Tokens) for authentication. The authentication flow includes:

1. **Token Generation**: Upon successful login/registration
2. **Token Verification**: Using middleware for protected routes
3. **Password Security**: Bcrypt hashing for password storage

### Security Features
- Password hashing using bcrypt
- JWT token expiration (10 hours)
- Bearer token authentication
- Secure token verification middleware

## Error Handling

The application implements comprehensive error handling:

1. **Validation Errors**: Using Zod schema validation
2. **Authentication Errors**: JWT verification and unauthorized access
3. **Database Errors**: Error handling for all database operations
4. **API Errors**: Proper HTTP status codes and error messages

### Common Error Responses
- 400: Bad Request (Invalid data)
- 401: Unauthorized Access
- 500: Internal Server Error

## Best Practices

When contributing to WhisperNetDB, please follow these guidelines:

1. **Code Style**
   - Use TypeScript types and interfaces
   - Follow the existing error handling patterns
   - Implement proper logging

2. **Security**
   - Never commit sensitive information
   - Always use environment variables for secrets
   - Validate all user inputs

3. **Testing**
   - Test new features thoroughly
   - Ensure backward compatibility
   - Document any breaking changes

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.