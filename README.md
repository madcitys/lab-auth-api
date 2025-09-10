# Authentication API

A simple Node.js + Express authentication API with MySQL integration.  
Features include signup, login with JWT, logout (with token revocation), and profile retrieval.

## Project Overview
- Built with Node.js, Express, and MySQL.
- Uses JWT for authentication.
- Includes token revocation to handle logout securely.
- Provides basic auth endpoints for signup, login, logout, and profile.

## Setup

1. Clone this repository:
   git clone <your-repo-url>
   cd <your-repo-folder>
Install dependencies:
npm install
Configure environment variables:
Create a .env file in the project root and update with your database credentials.

env
DB_HOST=localhost
DB_USER=root
DB_PASS=yourpassword
DB_NAME=lab_auth
DB_PORT=3306
SERVER_PORT=3000
JWT_SECRET=replace_with_a_long_random_string
JWT_EXPIRES=1h
Ensure you have a MySQL database created:


CREATE DATABASE lab_auth;
You should also create the required tables (users, revoked_tokens).

How to Run
Start the server:
npm start
Server will run at:

http://localhost:3000
Endpoints
Method	Endpoint	Description	Auth Required
GET	/api/health	Health check (server + db status)	No
POST	/api/auth/signup	Create a new user account	No
POST	/api/auth/login	Login and receive JWT token	No
POST	/api/auth/logout	Logout and revoke JWT token	Yes
GET	/api/profile	Get authenticated user profile	Yes

Notes
Tokens expire based on JWT_EXPIRES (default 1h).

Revoked tokens are stored in the revoked_tokens table to prevent reuse.