# Complete Backend File Summaries

## Configuration
- `.env`: Stores environment variables and sensitive configuration
- `.gitignore`: Specifies files to exclude from version control
- `package.json`: Defines project dependencies and scripts
- `package-lock.json`: Locks dependency versions

## Core Files
- `index.js`: Main entry point that initializes Express server

## Controllers
- `application.controller.js`: Handles job application logic
- `company.controller.js`: Manages company-related operations
- `job.controller.js`: Processes job posting and management
- `user.controller.js`: Handles user authentication and profiles

## Middlewares
- `isAuthenticated.js`: Authentication verification middleware
- `mutler.js`: File upload handling middleware

## Models
- `application.model.js`: Defines Application schema
- `company.model.js`: Defines Company schema
- `job.model.js`: Defines Job schema
- `user.model.js`: Defines User schema

## Routes
- `application.route.js`: Application-related API endpoints
- `company.route.js`: Company-related API endpoints
- `job.route.js`: Job-related API endpoints
- `user.route.js`: User-related API endpoints

## Utilities
- `cloudinary.js`: Cloudinary file upload service
- `datauri.js`: Converts files to data URIs
- `db.js`: Database connection handler
