# Arkiv File Storage API 📁

## Overview
Arkiv is a robust TypeScript-based backend API built with Express.js and Mongoose, designed for secure and efficient file storage and management. It leverages AWS S3 for scalable object storage and implements comprehensive user authentication with JWT and Passport.js.

## Features
- **User Authentication**: Secure user registration and login using JSON Web Tokens (JWT) and Passport.js, with bcryptjs for password hashing.
- **File Uploads & Storage**: Seamlessly upload files to AWS S3, providing scalable and reliable storage solutions.
- **File Management**: Comprehensive CRUD operations for user-uploaded files, including listing, downloading, and deleting.
- **API Key Management**: Generate and manage API keys for programmatic access, enabling third-party integrations or automated tasks.
- **Centralized Error Handling**: Robust error handling utilizing Zod for input validation and custom `AppError` classes for consistent error responses and specific error codes.
- **Structured Logging**: Integration with Winston for local logging and Logtail for centralized cloud logging, ensuring comprehensive monitoring and debugging capabilities.
- **CORS Configuration**: Secure Cross-Origin Resource Sharing (CORS) setup, allowing controlled access from specified frontend origins.
- **Graceful Shutdown**: Implemented graceful server shutdown to ensure data integrity and avoid service interruptions during restarts or deployments.

## Getting Started
To get the Arkiv backend API up and running on your local machine, follow these steps.

### Installation
🚀 Clone the repository and install dependencies:
```bash
git clone <repository-url>
cd backend
npm install
```

Once dependencies are installed, you can build the TypeScript project:
```bash
npm run build
```

To run the project in development mode with `nodemon` for live reloading:
```bash
npm run dev
```

To start the compiled production server:
```bash
npm start
```

### Environment Variables
The project requires several environment variables for configuration. Create a `.env` file in the root directory of the project and populate it with the following:

```ini
NODE_ENV=development # or production, test
PORT=3000

BASE_PATH=/api
MONGO_URI=mongodb://localhost:27017/arkivdb

JWT_SECRET=supersecretkey # A strong, complex secret for JWT signing
JWT_EXPIRES_IN=1d # e.g., 1h, 7d

LOG_LEVEL=info # e.g., info, debug, warn, error

AWS_ACCESS_KEY=YOUR_AWS_ACCESS_KEY_ID
AWS_SECRET_KEY=YOUR_AWS_SECRET_ACCESS_KEY
AWS_REGION=us-east-1 # e.g., us-east-1
AWS_S3_BUCKET=your-s3-bucket-name

LOGTAIL_SOURCE_TOKEN=YOUR_LOGTAIL_SOURCE_TOKEN
LOGTAIL_INGESTING_HOST=https://in.logtail.com # Logtail ingest endpoint

ALLOWED_ORIGINS=http://localhost:3000,https://uploadnest-alpha.vercel.app # Comma-separated list of allowed frontend origins
```

## API Documentation

**Note**: The specific route definitions (`src/routes/internal.ts`, `src/routes/public.ts`) were not provided in the code context. The endpoints documented below are inferred based on the project's models and common API design patterns.

### Base URL
The base URL for the API is configurable via the `BASE_PATH` environment variable. By default, it is:
`/api`

### Endpoints

#### `POST /api/v1/auth/register`
**Description**: Registers a new user account.
**Request**:
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "password": "StrongPassword123"
}
```
**Response**:
```json
{
  "message": "Registration successful",
  "user": {
    "_id": "65b93d0f0c0f8e0d4c8b4567",
    "name": "John Doe",
    "email": "john.doe@example.com",
    "profilePicture": null,
    "createdAt": "2024-01-31T12:00:00.000Z",
    "updatedAt": "2024-01-31T12:00:00.000Z"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```
**Errors**:
- `400 Bad Request`: Validation failed (e.g., invalid email format, password too weak).
- `409 Conflict`: `AUTH_EMAIL_ALREADY_EXISTS` if email is already registered.

#### `POST /api/v1/auth/login`
**Description**: Authenticates a user and returns an access token.
**Request**:
```json
{
  "email": "john.doe@example.com",
  "password": "StrongPassword123"
}
```
**Response**:
```json
{
  "message": "Login successful",
  "user": {
    "_id": "65b93d0f0c0f8e0d4c8b4567",
    "name": "John Doe",
    "email": "john.doe@example.com",
    "profilePicture": null,
    "createdAt": "2024-01-31T12:00:00.000Z",
    "updatedAt": "2024-01-31T12:00:00.000Z"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```
**Errors**:
- `401 Unauthorized`: `AUTH_USER_NOT_FOUND` if email not found or `ACCESS_UNAUTHORIZED` for invalid credentials.

#### `GET /api/v1/users/me`
**Description**: Retrieves the profile of the authenticated user.
**Authentication**: JWT Required
**Request**: None
**Response**:
```json
{
  "_id": "65b93d0f0c0f8e0d4c8b4567",
  "name": "John Doe",
  "email": "john.doe@example.com",
  "profilePicture": null,
  "createdAt": "2024-01-31T12:00:00.000Z",
  "updatedAt": "2024-01-31T12:00:00.000Z"
}
```
**Errors**:
- `401 Unauthorized`: `AUTH_INVALID_TOKEN` or `AUTH_TOKEN_NOT_FOUND`.
- `404 Not Found`: `AUTH_USER_NOT_FOUND` if user record is missing for the authenticated token.

#### `POST /api/v1/files/upload`
**Description**: Uploads a new file to AWS S3 for the authenticated user.
**Authentication**: JWT Required
**Request**: `multipart/form-data`
- `file`: The file to upload (required).
**Response**:
```json
{
  "message": "File uploaded successfully",
  "file": {
    "_id": "65b93d0f0c0f8e0d4c8b4568",
    "userId": "65b93d0f0c0f8e0d4c8b4567",
    "originalName": "document.pdf",
    "storageKey": "user-id/unique-file-id.pdf",
    "mimeType": "application/pdf",
    "size": 102400,
    "formattedSize": "100KB",
    "ext": "pdf",
    "uploadVia": "WEB",
    "url": "https://your-s3-bucket.s3.amazonaws.com/user-id/unique-file-id.pdf",
    "createdAt": "2024-01-31T12:05:00.000Z",
    "updatedAt": "2024-01-31T12:05:00.000Z"
  }
}
```
**Errors**:
- `401 Unauthorized`: Authentication errors.
- `400 Bad Request`: `FILE_UPLOAD_ERROR` if no file is provided or upload fails.
- `413 Entity Too Large`: If the uploaded file exceeds size limits.

#### `GET /api/v1/files`
**Description**: Lists all files belonging to the authenticated user.
**Authentication**: JWT Required
**Request**: Optional query parameters for pagination, sorting.
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 10)
**Response**:
```json
{
  "files": [
    {
      "_id": "65b93d0f0c0f8e0d4c8b4568",
      "userId": "65b93d0f0c0f8e0d4c8b4567",
      "originalName": "document.pdf",
      "storageKey": "user-id/unique-file-id.pdf",
      "mimeType": "application/pdf",
      "size": 102400,
      "formattedSize": "100KB",
      "ext": "pdf",
      "uploadVia": "WEB",
      "url": "https://your-s3-bucket.s3.amazonaws.com/user-id/unique-file-id.pdf",
      "createdAt": "2024-01-31T12:05:00.000Z",
      "updatedAt": "2024-01-31T12:05:00.000Z"
    }
  ],
  "totalFiles": 1,
  "currentPage": 1,
  "totalPages": 1
}
```
**Errors**:
- `401 Unauthorized`: Authentication errors.

#### `GET /api/v1/files/:fileId/download`
**Description**: Generates a pre-signed URL to download a specific file.
**Authentication**: JWT Required
**Request**: None
**Response**:
```json
{
  "message": "Pre-signed URL generated successfully",
  "downloadUrl": "https://your-s3-bucket.s3.amazonaws.com/user-id/unique-file-id.pdf?AWSAccessKeyId=..."
}
```
**Errors**:
- `401 Unauthorized`: Authentication errors.
- `404 Not Found`: `RESOURCE_NOT_FOUND` if the file does not exist or does not belong to the user.

#### `DELETE /api/v1/files/:fileId`
**Description**: Deletes a specific file from storage and the database.
**Authentication**: JWT Required
**Request**: None
**Response**:
```json
{
  "message": "File deleted successfully"
}
```
**Errors**:
- `401 Unauthorized`: Authentication errors.
- `404 Not Found`: `RESOURCE_NOT_FOUND` if the file does not exist or does not belong to the user.

#### `POST /api/v1/api-keys`
**Description**: Generates a new API key for the authenticated user.
**Authentication**: JWT Required
**Request**:
```json
{
  "name": "My New Integration Key"
}
```
**Response**:
```json
{
  "message": "API Key generated successfully",
  "apiKey": {
    "_id": "65b93d0f0c0f8e0d4c8b4569",
    "userId": "65b93d0f0c0f8e0d4c8b4567",
    "name": "My New Integration Key",
    "displayKey": "SECRET_KEY_EXAMPLE",
"rawKey": "SECRET_KEY_EXAMPLE",

    "createdAt": "2024-01-31T12:10:00.000Z",
    "updatedAt": "2024-01-31T12:10:00.000Z"
  }
}
```
**Errors**:
- `401 Unauthorized`: Authentication errors.
- `400 Bad Request`: Validation failed (e.g., missing name).

#### `GET /api/v1/api-keys`
**Description**: Lists all API keys belonging to the authenticated user.
**Authentication**: JWT Required
**Request**: None
**Response**:
```json
{
  "apiKeys": [
    {
      "_id": "65b93d0f0c0f8e0d4c8b4569",
      "userId": "65b93d0f0c0f8e0d4c8b4567",
      "name": "My New Integration Key",
      "displayKey": "SECRET_KEY_EXAMPLE",
     "rawKey": "SECRET_KEY_EXAMPLE",
      "createdAt": "2024-01-31T12:10:00.000Z",
      "updatedAt": "2024-01-31T12:10:00.000Z",
      "lastUsedAt": null
    }
  ]
}
```
**Errors**:
- `401 Unauthorized`: Authentication errors.

#### `DELETE /api/v1/api-keys/:keyId`
**Description**: Revokes (deletes) a specific API key belonging to the authenticated user.
**Authentication**: JWT Required
**Request**: None
**Response**:
```json
{
  "message": "API Key revoked successfully"
}
```
**Errors**:
- `401 Unauthorized`: Authentication errors.
- `404 Not Found`: `RESOURCE_NOT_FOUND` if the API key does not exist or does not belong to the user.

## Usage
Once the server is running, you can interact with the API using tools like Postman, Insomnia, cURL, or integrate it with your frontend application.

For example, to register a user using `cURL`:
```bash
curl -X POST \
  http://localhost:3000/api/v1/auth/register \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "Jane Doe",
    "email": "jane.doe@example.com",
    "password": "SecurePassword456"
  }'
```

To upload a file (example with `curl` using a dummy file):
```bash
# Create a dummy file for testing
echo "Hello Arkiv!" > test_file.txt

curl -X POST \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -F "file=@./test_file.txt" \
  http://localhost:3000/api/v1/files/upload
```

Remember to replace `YOUR_JWT_TOKEN` with a valid token obtained after successful user login.

## Technologies Used
| Technology          | Description                                    | Link                                                      |
| :------------------ | :--------------------------------------------- | :-------------------------------------------------------- |
| **Node.js**         | JavaScript runtime environment                 | [nodejs.org](https://nodejs.org/)                         |
| **TypeScript**      | Superset of JavaScript with static typing      | [typescriptlang.org](https://www.typescriptlang.org/)     |
| **Express.js**      | Fast, unopinionated, minimalist web framework  | [expressjs.com](https://expressjs.com/)                   |
| **Mongoose**        | MongoDB object data modeling (ODM) for Node.js | [mongoosejs.com](https://mongoosejs.com/)                 |
| **MongoDB**         | NoSQL document database                        | [mongodb.com](https://www.mongodb.com/)                   |
| **AWS S3**          | Scalable object storage in the cloud           | [aws.amazon.com/s3](https://aws.amazon.com/s3/)           |
| **JWT**             | JSON Web Tokens for secure authentication      | [jwt.io](https://jwt.io/)                                 |
| **Passport.js**     | Authentication middleware for Node.js          | [passportjs.org](http://www.passportjs.org/)              |
| **Bcryptjs**        | Password hashing library                       | [github.com/dcodeIO/bcrypt.js](https://github.com/dcodeIO/bcrypt.js) |
| **Zod**             | TypeScript-first schema declaration and validation | [zod.dev](https://zod.dev/)                               |
| **Winston**         | Universal logging library                      | [github.com/winstonjs/winston](https://github.com/winstonjs/winston) |
| **Logtail**         | Real-time logging platform                     | [logtail.com](https://logtail.com/)                       |
| **Multer**          | Node.js middleware for handling `multipart/form-data` | [github.com/expressjs/multer](https://github.com/expressjs/multer) |
| **Helmet**          | Secures Express apps by setting HTTP headers   | [helmetjs.github.io](https://helmetjs.github.io/)         |
| **CORS**            | Node.js CORS middleware                        | [github.com/expressjs/cors](https://github.com/expressjs/cors) |
| **Axios**           | Promise-based HTTP client                      | [axios-http.com](https://axios-http.com/)                 |
| **Nodemon**         | Monitors for changes and restarts automatically | [nodemon.io](https://nodemon.io/)                         |
| **Prettier**        | Code formatter                                 | [prettier.io](https://prettier.io/)                       |

## Contributing
We welcome contributions to the Arkiv project! If you'd like to contribute, please follow these guidelines:

✨ **Fork the Repository**: Start by forking the project to your GitHub account.

🌿 **Create a New Branch**: Create a new branch for your feature or bug fix:
```bash
git checkout -b feature/your-feature-name
```

💻 **Make Your Changes**: Implement your changes and ensure they align with the project's coding standards.

🧪 **Write Tests (if applicable)**: If adding new features, please include relevant tests to ensure functionality and prevent regressions.

✅ **Commit Your Changes**: Write clear and descriptive commit messages.

⬆️ **Push to Your Branch**: Push your changes to your forked repository:
```bash
git push origin feature/your-feature-name
```

🗣️ **Open a Pull Request**: Submit a pull request to the `main` branch of the original repository. Provide a detailed description of your changes and why they are necessary.

Thank you for helping improve Arkiv!

## Author Info
- **Developer**: Your Name
- **LinkedIn**: [Your LinkedIn Profile](https://www.linkedin.com/in/yourprofile)
- **Twitter**: [@YourTwitterHandle](https://twitter.com/YourTwitterHandle)
- **Portfolio**: [Your Portfolio Website](https://yourportfolio.com)

---

[![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen)](https://github.com/your-username/your-repo/actions)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![AWS S3](https://img.shields.io/badge/AWS_S3-569A31?style=flat&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/s3/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)

[![Readme was generated by Dokugen](https://img.shields.io/badge/Readme%20was%20generated%20by-Dokugen-brightgreen)](https://www.npmjs.com/package/dokugen)