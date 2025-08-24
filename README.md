# Arkiv File Storage API 📁

Arkiv is a robust and scalable backend service designed for secure file storage, management, and API key administration. Built with TypeScript and Express, it leverages MongoDB for data persistence and AWS S3 for object storage, providing a comprehensive solution for handling digital assets.

## Overview
This backend project implements a secure and efficient file storage and API key management system using TypeScript, Express.js, and MongoDB, with integrated AWS S3 for scalable object storage. It features robust authentication via JWT and Passport.js, comprehensive error handling, and structured logging.

## Technologies Used
| Technology         | Description                                     | Link                                              |
| :----------------- | :---------------------------------------------- | :------------------------------------------------ |
| ![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white) | Primary language for type-safe development      | [TypeScript](https://www.typescriptlang.org/)     |
| ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white) | JavaScript runtime environment                  | [Node.js](https://nodejs.org/en)                  |
| ![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white) | Web application framework for Node.js           | [Express.js](https://expressjs.com/)              |
| ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white) | NoSQL database for flexible data storage        | [MongoDB](https://www.mongodb.com/)               |
| ![Mongoose](https://img.shields.io/badge/Mongoose-800000?style=for-the-badge&logo=mongoose&logoColor=white) | MongoDB object data modeling (ODM) for Node.js  | [Mongoose](https://mongoosejs.com/)               |
| ![AWS S3](https://img.shields.io/badge/AWS_S3-569A31?style=for-the-badge&logo=amazon-s3&logoColor=white) | Scalable object storage service                 | [AWS S3](https://aws.amazon.com/s3/)              |
| ![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=json-web-tokens&logoColor=white) | JSON Web Tokens for secure authentication       | [JWT](https://jwt.io/)                            |
| ![Passport.js](https://img.shields.io/badge/Passport.js-34E27A?style=for-the-badge&logo=passport&logoColor=white) | Authentication middleware for Node.js           | [Passport.js](https://www.passportjs.org/)        |
| ![Winston](https://img.shields.io/badge/Winston-1D7F60?style=for-the-badge&logo=winston&logoColor=white) | Comprehensive logging library                   | [Winston](https://github.com/winstonjs/winston)   |
| ![Zod](https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white) | TypeScript-first schema declaration and validation | [Zod](https://zod.dev/)                         |
| ![Multer](https://img.shields.io/badge/Multer-D83A56?style=for-the-badge&logo=multer&logoColor=white) | Middleware for handling `multipart/form-data`   | [Multer](https://github.com/expressjs/multer)     |
| ![Archiver](https://img.shields.io/badge/Archiver-E6741F?style=for-the-badge&logo=archiver&logoColor=white) | Library for creating zip and other archive formats | [Archiver](https://archiverjs.com/)               |

## Features
-   **User Authentication**: Secure user registration, login, and profile management using JWT.
-   **API Key Management**: Generate, list, and revoke API keys for programmatic access.
-   **File Storage**: Upload, retrieve, list, download, and delete files securely.
-   **Scalable Storage**: Integration with AWS S3 for highly available and durable file storage.
-   **Usage Tracking**: Monitor user storage consumption.
-   **File Archiving**: Ability to archive multiple files into a single compressed format.
-   **Role-Based Access Control**: (Inferred) Secure access to resources based on user authentication and potentially API keys.
-   **Centralized Logging**: Structured logging with Winston and Logtail for production environments.
-   **Robust Error Handling**: Comprehensive error management for API stability.

## Getting Started
To get this project up and running on your local machine, follow these steps.

### Installation
1.  **Clone the repository**:
    ```bash
    git clone <repository-url>
    cd Arkiv/backend
    ```
2.  **Install dependencies**:
    ```bash
    npm install
    ```
3.  **Build the TypeScript project** (for production deployment):
    ```bash
    npm run build
    ```

### Environment Variables
Create a `.env` file in the root directory of the project and populate it with the following variables:

```
NODE_ENV=development
PORT=3000

BASE_PATH=/api
MONGO_URI=mongodb://localhost:27017/arkivdb

JWT_SECRET=supersecretjwtkey_do_not_share
JWT_EXPIRES_IN=1d

LOG_LEVEL=info

AWS_ACCESS_KEY=YOUR_AWS_ACCESS_KEY_ID
AWS_SECRET_KEY=YOUR_AWS_SECRET_ACCESS_KEY
AWS_REGION=us-east-1
AWS_S3_BUCKET=your-arkiv-s3-bucket-name

LOGTAIL_SOURCE_TOKEN=YOUR_LOGTAIL_SOURCE_TOKEN
LOGTAIL_INGESTING_HOST=https://in.logtail.com

ALLOWED_ORIGINS=http://localhost:5173,https://your-frontend-domain.com
```

### Running the Application
*   **Development**:
    ```bash
    npm run dev
    ```
*   **Production**:
    ```bash
    npm run start
    ```

## Usage
Once the server is running, you can interact with the Arkiv API using tools like Postman, Insomnia, or by integrating it with your client-side applications.

1.  **Register a new user**: Use the `POST /api/v1/auth/register` endpoint to create an account.
2.  **Login and obtain a JWT**: Use `POST /api/v1/auth/login` to authenticate and receive an access token. Include this token in the `Authorization: Bearer <token>` header for all protected endpoints.
3.  **Manage Files**: Utilize the file upload, listing, and download endpoints to handle your digital assets.
4.  **Manage API Keys**: If you need programmatic access without a user session, create API keys via `POST /api/v1/api-keys`. Pass the raw API key in an `X-Api-Key` header.

## API Documentation

### Base URL
`http://localhost:3000/api/v1` (adjust port and domain as per your environment and deployment)

### Endpoints
#### GET /
**Overview**: A simple health check endpoint to verify server status.

**Request**:
```
No payload required.
```

**Response**:
```json
{
  "message": "Hello Dear, welcome to ARKIV API"
}
```

**Errors**:
-   `500 Internal Server Error`: Generic server error.

#### POST /api/v1/auth/register
**Overview**: Registers a new user account.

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
  "_id": "65e94b0c7c7f8a001a9d1d4d",
  "name": "John Doe",
  "email": "john.doe@example.com",
  "profilePicture": null,
  "createdAt": "2024-03-07T12:00:00.000Z",
  "updatedAt": "2024-03-07T12:00:00.000Z",
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Errors**:
-   `400 Bad Request`: Validation failed (e.g., missing fields, invalid email format, password too weak).
-   `409 Conflict`: `AUTH_EMAIL_ALREADY_EXISTS` (email already registered).

#### POST /api/v1/auth/login
**Overview**: Authenticates a user and returns an access token.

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
  "user": {
    "_id": "65e94b0c7c7f8a001a9d1d4d",
    "name": "John Doe",
    "email": "john.doe@example.com",
    "profilePicture": null,
    "createdAt": "2024-03-07T12:00:00.000Z",
    "updatedAt": "2024-03-07T12:00:00.000Z"
  },
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Errors**:
-   `400 Bad Request`: Validation failed (e.g., missing fields).
-   `401 Unauthorized`: `AUTH_USER_NOT_FOUND` or `ACCESS_UNAUTHORIZED` (invalid credentials).

#### GET /api/v1/auth/me
**Overview**: Retrieves the authenticated user's profile information. Requires an access token.

**Request**:
```
No payload required.
Headers:
  Authorization: Bearer <access_token>
```

**Response**:
```json
{
  "_id": "65e94b0c7c7f8a001a9d1d4d",
  "name": "John Doe",
  "email": "john.doe@example.com",
  "profilePicture": null,
  "createdAt": "2024-03-07T12:00:00.000Z",
  "updatedAt": "2024-03-07T12:00:00.000Z"
}
```

**Errors**:
-   `401 Unauthorized`: `AUTH_INVALID_TOKEN` or `ACCESS_UNAUTHORIZED` (missing/invalid token).
-   `404 Not Found`: `AUTH_USER_NOT_FOUND` (user not found, despite valid token).

#### POST /api/v1/files/upload
**Overview**: Uploads a single file to AWS S3. Requires authentication.
`Content-Type` header must be `multipart/form-data`.

**Request**:
```
Form Data:
  file: [binary file data]
  uploadVia: "WEB" or "API"
```

**Response**:
```json
{
  "_id": "65e94b0c7c7f8a001a9d1d4d",
  "userId": "65e94b0c7c7f8a001a9d1d4c",
  "originalName": "document.pdf",
  "storageKey": "user-id/unique-id-document.pdf",
  "mimeType": "application/pdf",
  "size": 102400,
  "formattedSize": "100KB",
  "ext": "pdf",
  "uploadVia": "WEB",
  "url": "https://your-s3-bucket.s3.amazonaws.com/user-id/unique-id-document.pdf",
  "createdAt": "2024-03-07T12:00:00.000Z",
  "updatedAt": "2024-03-07T12:00:00.000Z"
}
```

**Errors**:
-   `400 Bad Request`: `FILE_UPLOAD_ERROR` (e.g., no file provided), `VALIDATION_ERROR` (invalid `uploadVia`).
-   `401 Unauthorized`: `ACCESS_UNAUTHORIZED` (missing/invalid token or API key).
-   `413 Entity Too Large`: File size exceeds limits.
-   `500 Internal Server Error`: `FILE_UPLOAD_ERROR` (S3 upload failure).

#### GET /api/v1/files
**Overview**: Retrieves a list of files uploaded by the authenticated user.

**Request**:
```
No payload required.
Headers:
  Authorization: Bearer <access_token>
  (Optional) X-Api-Key: <raw_api_key>
Query Parameters:
  page: (optional) Page number, default 1
  limit: (optional) Items per page, default 10
  search: (optional) Filter by originalName
```

**Response**:
```json
{
  "total": 5,
  "page": 1,
  "limit": 10,
  "files": [
    {
      "_id": "65e94b0c7c7f8a001a9d1d4d",
      "userId": "65e94b0c7c7f8a001a9d1d4c",
      "originalName": "document.pdf",
      "storageKey": "user-id/unique-id-document.pdf",
      "mimeType": "application/pdf",
      "size": 102400,
      "formattedSize": "100KB",
      "ext": "pdf",
      "uploadVia": "WEB",
      "url": "https://your-s3-bucket.s3.amazonaws.com/user-id/unique-id-document.pdf",
      "createdAt": "2024-03-07T12:00:00.000Z",
      "updatedAt": "2024-03-07T12:00:00.000Z"
    },
    {
      "_id": "65e94b0c7c7f8a001a9d1d4e",
      "userId": "65e94b0c7c7f8a001a9d1d4c",
      "originalName": "image.png",
      "storageKey": "user-id/unique-id-image.png",
      "mimeType": "image/png",
      "size": 51200,
      "formattedSize": "50KB",
      "ext": "png",
      "uploadVia": "API",
      "url": "https://your-s3-bucket.s3.amazonaws.com/user-id/unique-id-image.png",
      "createdAt": "2024-03-07T12:05:00.000Z",
      "updatedAt": "2024-03-07T12:05:00.000Z"
    }
  ]
}
```

**Errors**:
-   `401 Unauthorized`: `ACCESS_UNAUTHORIZED` (missing/invalid token or API key).

#### GET /api/v1/files/:id
**Overview**: Retrieves details for a specific file by its ID.

**Request**:
```
No payload required.
Headers:
  Authorization: Bearer <access_token>
  (Optional) X-Api-Key: <raw_api_key>
URL Parameters:
  id: The ID of the file (e.g., `65e94b0c7c7f8a001a9d1d4d`)
```

**Response**:
```json
{
  "_id": "65e94b0c7c7f8a001a9d1d4d",
  "userId": "65e94b0c7c7f8a001a9d1d4c",
  "originalName": "document.pdf",
  "storageKey": "user-id/unique-id-document.pdf",
  "mimeType": "application/pdf",
  "size": 102400,
  "formattedSize": "100KB",
  "ext": "pdf",
  "uploadVia": "WEB",
  "url": "https://your-s3-bucket.s3.amazonaws.com/user-id/unique-id-document.pdf",
  "createdAt": "2024-03-07T12:00:00.000Z",
  "updatedAt": "2024-03-07T12:00:00.000Z"
}
```

**Errors**:
-   `401 Unauthorized`: `ACCESS_UNAUTHORIZED` (missing/invalid token or API key).
-   `404 Not Found`: `RESOURCE_NOT_FOUND` (file not found or does not belong to user).

#### GET /api/v1/files/:id/download
**Overview**: Generates a pre-signed URL to download a specific file from AWS S3.

**Request**:
```
No payload required.
Headers:
  Authorization: Bearer <access_token>
  (Optional) X-Api-Key: <raw_api_key>
URL Parameters:
  id: The ID of the file to download
```

**Response**:
```json
{
  "downloadUrl": "https://your-s3-bucket.s3.amazonaws.com/user-id/unique-id-document.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256..."
}
```

**Errors**:
-   `401 Unauthorized`: `ACCESS_UNAUTHORIZED` (missing/invalid token or API key).
-   `404 Not Found`: `RESOURCE_NOT_FOUND` (file not found or does not belong to user).
-   `500 Internal Server Error`: `INTERNAL_SERVER_ERROR` (S3 pre-signing error).

#### DELETE /api/v1/files/:id
**Overview**: Deletes a specific file from AWS S3 and the database.

**Request**:
```
No payload required.
Headers:
  Authorization: Bearer <access_token>
  (Optional) X-Api-Key: <raw_api_key>
URL Parameters:
  id: The ID of the file to delete
```

**Response**:
```json
{
  "message": "File deleted successfully"
}
```

**Errors**:
-   `401 Unauthorized`: `ACCESS_UNAUTHORIZED` (missing/invalid token or API key).
-   `404 Not Found`: `RESOURCE_NOT_FOUND` (file not found or does not belong to user).
-   `500 Internal Server Error`: `INTERNAL_SERVER_ERROR` (S3 deletion failure).

#### POST /api/v1/files/archive
**Overview**: Archives multiple specified files into a single ZIP file and initiates download.

**Request**:
```json
{
  "fileIds": ["65e94b0c7c7f8a001a9d1d4d", "65e94b0c7c7f8a001a9d1d4e"]
}
```

**Response**:
```
Downloads a .zip file.
```

**Errors**:
-   `400 Bad Request`: `VALIDATION_ERROR` (e.g., `fileIds` is empty or not an array).
-   `401 Unauthorized`: `ACCESS_UNAUTHORIZED` (missing/invalid token or API key).
-   `404 Not Found`: `RESOURCE_NOT_FOUND` (one or more files not found or do not belong to user).
-   `500 Internal Server Error`: `INTERNAL_SERVER_ERROR` (archiving or stream error).

#### POST /api/v1/api-keys
**Overview**: Generates and creates a new API key for the authenticated user.

**Request**:
```json
{
  "name": "My New Integration Key"
}
```

**Response**:
```json
{
  "key": {
    "_id": "65e94b0c7c7f8a001a9d1d4f",
    "userId": "65e94b0c7c7f8a001a9d1d4c",
    "name": "My New Integration Key",
    "displayKey": "sk_live_abcd...",
    "createdAt": "2024-03-07T12:00:00.000Z",
    "updatedAt": "2024-03-07T12:00:00.000Z"
  },
  "rawKey": "sk_live_abcdef1234567890abcdef1234567890"
}
```

**Errors**:
-   `400 Bad Request`: `VALIDATION_ERROR` (missing `name`).
-   `401 Unauthorized`: `ACCESS_UNAUTHORIZED` (missing/invalid token).

#### GET /api/v1/api-keys
**Overview**: Retrieves a list of API keys associated with the authenticated user.

**Request**:
```
No payload required.
Headers:
  Authorization: Bearer <access_token>
```

**Response**:
```json
{
  "apiKeys": [
    {
      "_id": "65e94b0c7c7f8a001a9d1d4f",
      "userId": "65e94b0c7c7f8a001a9d1d4c",
      "name": "My New Integration Key",
      "displayKey": "sk_live_abcd...",
      "lastUsedAt": "2024-03-07T12:10:00.000Z",
      "createdAt": "2024-03-07T12:00:00.000Z",
      "updatedAt": "2024-03-07T12:00:00.000Z"
    }
  ]
}
```

**Errors**:
-   `401 Unauthorized`: `ACCESS_UNAUTHORIZED` (missing/invalid token).

#### DELETE /api/v1/api-keys/:id
**Overview**: Deletes a specific API key by its ID.

**Request**:
```
No payload required.
Headers:
  Authorization: Bearer <access_token>
URL Parameters:
  id: The ID of the API key to delete
```

**Response**:
```json
{
  "message": "API key deleted successfully"
}
```

**Errors**:
-   `401 Unauthorized`: `ACCESS_UNAUTHORIZED` (missing/invalid token).
-   `404 Not Found`: `RESOURCE_NOT_FOUND` (API key not found or does not belong to user).

## Contributing
We welcome contributions to Arkiv! To contribute, please follow these steps:

*   **Fork the repository**: Create your own fork of the project.
*   **Create a new branch**: Branch off from `main` for your feature or bug fix.
*   **Implement your changes**: Write clean, well-documented code following the project's style.
*   **Test your changes**: Ensure your code works as expected and doesn't introduce regressions.
*   **Submit a Pull Request**: Provide a clear description of your changes and why they are needed.

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details. (Note: No LICENSE file was provided in the project context, so this is a placeholder assuming a common open-source license.)

## Author Info

*   **Your Name**
    *   [LinkedIn](https://linkedin.com/in/yourusername)
    *   [Twitter](https://twitter.com/yourusername)
    *   [Portfolio](https://yourportfolio.com)

---
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![AWS S3](https://img.shields.io/badge/AWS_S3-569A31?style=for-the-badge&logo=amazon-s3&logoColor=white)](https://aws.amazon.com/s3/)
[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

[![Readme was generated by Dokugen](https://img.shields.io/badge/Readme%20was%20generated%20by-Dokugen-brightgreen)](https://www.npmjs.com/package/dokugen)