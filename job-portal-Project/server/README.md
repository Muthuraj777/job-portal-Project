# Server Folder - Backend Implementation

## Overview
The server folder contains the backend application built with Node.js, Express, and MongoDB. This section details the backend architecture, APIs, and implementation.

## Folder Structure
- config/: Configuration files for database, cloudinary, etc.
- controllers/: Business logic for companies, jobs, users
- middleware/: Authentication middleware
- models/: MongoDB schemas
- routes/: API route definitions
- utils/: Utility functions like token generation
- server.js: Main server file

## Key Controllers
- companyController: Handles company registration, login, job management
- jobController: Manages job CRUD operations
- userController: Handles user data and applications
- webhooks: Processes Clerk webhooks

## Technologies
- Node.js & Express
- MongoDB & Mongoose
- JWT for authentication
- Cloudinary for file storage
- Multer for file uploads

## Implementation Details
The backend provides RESTful APIs for job posting, application management, and user authentication. It integrates with MongoDB for data storage and uses JWT for company authentication.

**Image Prompts:**
1. Image 1: Server architecture diagram.
2. Image 2: API endpoint documentation.
3. Image 3: Database schema visualization.
4. Image 4: Authentication flow chart.
5. Image 5: File upload process diagram.