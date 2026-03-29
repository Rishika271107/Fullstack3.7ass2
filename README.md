# User Registration Application

A complete end-to-end user registration flow with React frontend, Express backend, and MongoDB database.

## Features

- ✅ Responsive registration form with React hooks
- ✅ Client-side validation with real-time error messages
- ✅ Backend form validation with Express
- ✅ Password hashing with bcrypts
- ✅ MongoDB database integration
- ✅ Clean, modern UI with CSS
- ✅ Error handling throughout

## Project Structure

```
FullStack3.7ass/
├── backend/
│   ├── models/
│   │   └── User.js          # MongoDB User schema
│   ├── routes/
│   │   └── users.js         # User registration routes
│   ├── server.js            # Express server setup
│   ├── package.json         # Backend dependencies
│   └── .env.example         # Environment variables template
├── frontend/
│   ├── src/
│   │   ├── RegistrationForm.js   # Main registration form component
│   │   ├── RegistrationForm.css  # Form styling
│   │   ├── App.js                # Main App component
│   │   └── index.js              # React entry point
│   ├── public/
│   │   └── index.html       # HTML template
│   ├── package.json         # Frontend dependencies
│   └── .env.example         # Environment variables template
└── README.md                # This file
```

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MongoDB (local or Atlas)

## Installation & Setup

### 1. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file (copy from `.env.example`):

```
MONGODB_URI=mongodb://localhost:27017/registration
PORT=5000
NODE_ENV=development
```

For MongoDB Atlas, update MONGODB_URI:

```
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/registration?retryWrites=true&w=majority
```

Start the backend server:

```bash
npm run dev
```

The server should run on `http://localhost:5000`

### 2. Frontend Setup

In a new terminal:

```bash
cd frontend
npm install
```

Create a `.env` file:

```
REACT_APP_API_URL=http://localhost:5000
```

**Note:** The frontend uses the `"proxy"` field in package.json to forward API requests to the backend.

Start the frontend:

```bash
npm start
```

The application should open on `http://localhost:3000`

## API Endpoints

### Register User

- **URL:** `/api/users/register`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Body:**

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "confirmPassword": "password123"
}
```

**Success Response (201):**

```json
{
  "success": true,
  "message": "User registered successfully",
  "user": {
    "id": "user_id",
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

**Error Response (400):**

```json
{
  "success": false,
  "errors": [
    {
      "field": "email",
      "message": "User already exists with this email"
    }
  ]
}
```

## Validation Rules

### Client-Side (React)

- Name: minimum 2 characters
- Email: valid email format
- Password: minimum 6 characters
- Confirm Password: must match password

### Server-Side (Express)

- All fields are required
- Name: minimum 2 characters
- Email: unique, valid email format
- Password: minimum 6 characters
- Passwords must match

## Database Verification

To verify users are stored correctly in MongoDB:

**Using MongoDB CLI:**

```bash
mongo
use registration
db.users.find()
```

**Using MongoDB Atlas (if using cloud):**

1. Go to your Atlas cluster
2. Click "Collections"
3. Navigate to `registration` database → `users` collection
4. View stored documents

**Note:** Passwords are hashed using bcrypt and will appear as encrypted strings.

## Project Flow Explanation

### 1. User Registration Flow

1. User enters form data (name, email, password, confirm password)
2. Form validates inputs on the client side
3. If validation passes, data is sent to backend API
4. Backend validates and checks for duplicate email
5. Password is hashed using bcrypt
6. User is saved to MongoDB
7. Success message is displayed to user

### 2. Frontend Validation (RegistrationForm.js)

- Real-time validation as user types
- Clear error messages for each field
- Form submission prevented if validation fails
- Loading state during API request
- Success message displayed after registration

### 3. Backend validation (routes/users.js)

- Express validator middleware checks inputs
- Email uniqueness verified
- Password hashing in pre-save middleware
- Detailed error responses sent to frontend

### 4. Database (models/User.js)

- MongoDB schema with field validation
- bcrypt password hashing before save
- Timestamps for creation and updates
- Password field hidden by default (select: false)

## Next Steps

### Testing

1. Start both servers (backend and frontend)
2. Navigate to `http://localhost:3000`
3. Fill out the registration form
4. Verify successful registration message
5. Check MongoDB to confirm user data and hashed password

### git & Pull Request

1. Initialize git: `git init`
2. Create feature branch: `git checkout -b feature/user-registration`
3. Stage changes: `git add .`
4. Commit: `git commit -m "feat: implement user registration flow"`
5. Push: `git push origin feature/user-registration`
6. Create Pull Request on GitHub

### Video Demo

Record a 3-5 minute video showing:

1. Code explanation (form, validation, API, model)
2. Live demo of registration
3. Successful registration message
4. MongoDB verification
5. Summary of implementation

## Troubleshooting

### Backend Connection Issues

- Ensure MongoDB is running
- Check `MONGODB_URI` in `.env`
- Verify port 5000 is not in use

### Frontend Not Connecting to Backend

- Ensure backend is running on port 5000
- Check browser console for CORS errors
- Verify `proxy` field in frontend package.json

### Validation Not Working

- Client-side errors clear when user tries to fix
- Server-side validates even if client validation passes
- Check browser console for network errors

## Technologies Used

- **Frontend:** React, CSS, Fetch API
- **Backend:** Node.js, Express, Express Validator
- **Database:** MongoDB with Mongoose
- **Security:** bcryptjs for password hashing, CORS

## License

ISC

## User Registration Assignment

Implemented end-to-end user registration flow with React frontend, Express backend, and MongoDB integration.

## User Registration Assignment

This branch contains the user registration flow implementation for submission.

## Assignment Submission

User Registration Flow completed with React, Express, MongoDB.
