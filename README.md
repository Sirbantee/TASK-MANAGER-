Task Manager API 🚀
A complete backend Task Management system with JWT authentication, built with Node.js, Express, MongoDB, and JWT.

✨ Features
User Authentication (Register/Login with JWT)

CRUD Operations for tasks (Create, Read, Update, Delete)

User-specific tasks (Users only see their own tasks)

Task prioritization (Low, Medium, High)

Due dates and completion status

RESTful API with proper error handling

🛠 Tech Stack
Backend: Node.js, Express.js

Database: MongoDB with Mongoose

Authentication: JWT (JSON Web Tokens)

Security: bcryptjs for password hashing

Validation: express-validator

Development: Nodemon for auto-restart

📁 Project Structure
text
task-manager/
├── server.js              # Main server file
├── package.json           # Dependencies and scripts
├── .env                   # Environment variables
├── models/
│   ├── User.js           # User data model
│   └── Task.js           # Task data model
├── routes/
│   ├── auth.js           # Authentication routes
│   └── tasks.js          # Task management routes
└── middleware/
    └── auth.js           # JWT protection middleware
🚀 Quick Start
Prerequisites
Node.js (v14 or higher)

MongoDB (local or Atlas)

Postman or curl for testing

Installation
Clone and setup

bash
git clone <repository-url>
cd task-manager
Install dependencies

bash
npm install
Set up environment variables

bash
# Create .env file and add:
PORT=5000
MONGODB_URI=mongodb://localhost:27017/taskmanager
JWT_SECRET=your_super_secret_jwt_key_here
Start MongoDB

bash
# In a separate terminal
mongod
Run the server

bash
# Development (with auto-restart)
npm run dev

# Production
npm start
📡 API Endpoints
Authentication Routes
Method	Endpoint	Description	Auth Required
POST	/api/auth/register	Register new user	No
POST	/api/auth/login	Login user	No
GET	/api/auth/me	Get current user	Yes
Task Routes
Method	Endpoint	Description	Auth Required
GET	/api/tasks	Get user's tasks	Yes
POST	/api/tasks	Create new task	Yes
PUT	/api/tasks/:id	Update task	Yes
DELETE	/api/tasks/:id	Delete task	Yes
🔐 Authentication
All protected routes require a JWT token in the header:

text
Authorization: Bearer <your_jwt_token>
🧪 Testing the API
1. Register a User
bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "john_doe",
    "email": "john@email.com",
    "password": "password123"
  }'
2. Login & Get Token
bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@email.com",
    "password": "password123"
  }'
3. Create a Task (Use token from login)
bash
curl -X POST http://localhost:5000/api/tasks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{
    "title": "Learn Node.js",
    "description": "Build RESTful APIs with Express",
    "priority": "high",
    "dueDate": "2024-12-31"
  }'
4. Get User's Tasks
bash
curl -X GET http://localhost:5000/api/tasks \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
📋 Task Model
javascript
{
  "title": "String (required)",
  "description": "String (optional)",
  "completed": "Boolean (default: false)",
  "priority": "String (enum: low, medium, high)",
  "dueDate": "Date (optional)",
  "user": "ObjectId (required - auto-added)"
}
🔧 Development
Scripts
npm start - Start production server

npm run dev - Start development server with nodemon

npm test - Run tests (if available)

Environment Variables
PORT - Server port (default: 5000)

MONGODB_URI - MongoDB connection string

JWT_SECRET - Secret key for JWT tokens

NODE_ENV - Environment (development/production)

🐳 Docker Support
bash
# Build and run with Docker
docker-compose up --build

# Services will be available at:
# API: http://localhost:5000
# MongoDB: localhost:27017
🛡️ Security Features
Password hashing with bcryptjs

JWT token expiration (30 days)

CORS enabled

Input validation

No sensitive data in responses

User-specific data access

🤝 Error Handling
The API returns appropriate HTTP status codes:

200 - Success

201 - Created

400 - Bad Request (validation errors)

401 - Unauthorized (invalid token)

404 - Not Found

500 - Internal Server Error

📝 License
MIT License - feel free to use for learning and projects!

🆘 Troubleshooting
Common Issues
MongoDB Connection Error

Ensure MongoDB is running: mongod

Check connection string in .env

Port Already in Use

Change PORT in .env or use: npx kill-port 5000

JWT Errors

Verify JWT_SECRET is set in .env

Check token in Authorization header
