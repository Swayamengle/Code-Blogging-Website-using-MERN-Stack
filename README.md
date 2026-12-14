# Code Blogging & Q&A Platform (MERN Stack)

A full-stack code blogging and community Q&A web application built with the MERN stack (MongoDB, Express.js, React, Node.js), styled with Tailwind CSS, and integrated with Firebase for client-side media/app services.

## Overview

This platform allows users to register, log in, publish code blogs, browse posts in grid or list views, like posts, and engage through comments and nested replies. The backend provides a RESTful API powered by Express and Mongoose, while the frontend is a React 18 single-page application that proxies API requests to the backend.

## Main Features

- **User Authentication**: Account registration and login with `bcrypt` password hashing.
- **User Profiles**: View and update user profile details (`username`, `email`, `profilePic`, `about`, and `myBlogs`).
- **Blog Publishing & Management**: Create, read, update, and delete blog posts with title, content, category, and cover image.
- **Interactive Engagement**: Like blogs, post comments (`reviews`), and add nested replies to comments.
- **Multiple Views & UI**: Grid view (`GrView`) and List view (`LiView`) components, dark/light theme context (`themeContext`), loading states, and responsive navigation.
- **Client-Side State Management**: React Context API (`blogContext`, `loginContext`, `themeContext`) paired with reducers.

## Tech Stack

### Backend (`API/`)
- **Runtime**: Node.js
- **Framework**: Express.js (`^4.18.2`)
- **Database**: MongoDB with Mongoose (`^7.5.1`)
- **Security**: `bcrypt` (`^5.1.1`), `jsonwebtoken` (`^9.0.2`)
- **Configuration**: `dotenv` (`^16.3.1`)
- **Dev Tooling**: `nodemon` (`^3.0.1`)

### Frontend (`clients/`)
- **Library**: React (`^18.2.0`), React DOM (`^18.2.0`)
- **Routing**: `react-router-dom` (`^6.16.0`)
- **HTTP Client**: `axios` (`^1.5.0`)
- **Styling**: Tailwind CSS (`^3.3.3`), `aos` (`^2.3.4`), `swiper` (`^10.2.0`)
- **Icons & Utilities**: `react-icons` (`^4.11.0`), `timeago.js` (`^4.0.2`), `firebase` (`^10.5.0`)
- **Build Tooling**: `react-scripts` (`5.0.1`)

## Project Structure

```text
Code blog website using MERN STACK/
├── API/
│   ├── Models/
│   │   ├── blogModel.js       # Mongoose schema for blogs, comments, and replies
│   │   └── userModel.js       # Mongoose schema for users
│   ├── Routes/
│   │   ├── BlogRoutes.js      # Blog CRUD, likes, comments, and replies endpoints
│   │   └── UserRoutes.js      # User registration, login, and profile endpoints
│   ├── .env.example           # Example environment variables for backend
│   ├── app.js                 # Express app setup, MongoDB connection, route mounting
│   └── package.json           # Backend dependencies and scripts
├── clients/
│   ├── public/                # Static public assets (index.html, icons, manifest)
│   ├── src/
│   │   ├── Components/        # Reusable UI components (Navbar, GrView, LiView, Loading)
│   │   ├── Context/           # React Contexts (blogContext, loginContext, themeContext)
│   │   ├── Images/            # Static images and SVGs
│   │   ├── Pages/             # Page components (Blogs, Account, Login, Register, etc.)
│   │   ├── Reducer/           # State reducers
│   │   ├── App.js             # Main React application component
│   │   ├── firebase.js        # Firebase initialization
│   │   └── index.js           # React entry point
│   ├── package.json           # Frontend dependencies, scripts, and API proxy
│   └── tailwind.config.js     # Tailwind CSS configuration
├── .gitignore                 # Git ignore rules
└── README.md                  # Project documentation
```

## Prerequisites

- **Node.js** (v16 or higher recommended)
- **npm** (comes with Node.js)
- **MongoDB** (local MongoDB instance or a MongoDB Atlas cluster)

## Installation Steps

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Swayamengle/Code-Blogging-Website-using-MERN-Stack.git
   cd Code-Blogging-Website-using-MERN-Stack
   ```

2. **Install backend dependencies**:
   ```powershell
   cd API
   npm install
   ```

3. **Install frontend dependencies**:
   ```powershell
   cd ../clients
   npm install
   ```

## Environment Variables

Create a `.env` file inside the `API/` directory based on `API/.env.example`:

```env
MONOGO_URL=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<database>?retryWrites=true&w=majority
PORT=1232
```

- `MONOGO_URL`: Your MongoDB connection string (note the variable name `MONOGO_URL` as used in `API/app.js`).
- `PORT`: Port for the Express server (defaults to `1232` if omitted).

## How to Run the Backend

From the `API/` directory:

```powershell
npm start
```

This runs `nodemon app.js`. When configured with a valid `MONOGO_URL`, the server connects to MongoDB and listens on `http://localhost:1232`.

## How to Run the Frontend

From the `clients/` directory (PowerShell):

```powershell
$env:DANGEROUSLY_DISABLE_HOST_CHECK="true"
npm start
```

The React development server starts on `http://localhost:3000` and proxies `/api/` requests to `http://localhost:1232/api/` (configured in `clients/package.json`).

## API Routes / Endpoints

### User Routes (`/api/users`)
- `POST /api/users/register` — Register a new user (hashes password with `bcrypt`).
- `POST /api/users/login` — Authenticate an existing user by `username` and `password`.
- `GET /api/users/` — Retrieve all users.
- `GET /api/users/:id` — Retrieve a specific user by ID.
- `PUT /api/users/:id` — Update user profile (requires `req.body.userId === req.params.id`).

### Blog Routes (`/api/blogs`)
- `POST /api/blogs/` — Create a new blog post and push it to the author's `myBlogs` array.
- `GET /api/blogs/` — Retrieve all blog posts.
- `GET /api/blogs/:id` — Retrieve a single blog post by ID.
- `PUT /api/blogs/:id` — Update a blog post by ID.
- `DELETE /api/blogs/:id` — Delete a blog post by ID and remove it from the author's `myBlogs`.

## Authentication Flow

1. **Registration**: The frontend (`Register.jsx`) sends `username`, `email`, and `password` to `POST /api/users/register`. The backend generates a salt with `bcrypt`, hashes the password, and stores the user in MongoDB.
2. **Login**: The frontend (`Login.jsx`) sends `username` and `password` to `POST /api/users/login`. The backend looks up the user, compares the password using `bcrypt.compare`, and returns the user object on success.
3. **Session State**: User login state is managed on the client via `loginContext.jsx`.

## Database Models

### User (`API/Models/userModel.js`)
- `username` (String, required, unique, max 30)
- `email` (String, required, unique)
- `password` (String, required, hashed)
- `profilePic` (String, optional)
- `about` (String, min 10, max 100)
- `myBlogs` (Array, default `[]`)
- `timestamps`: `createdAt`, `updatedAt`

### Blog (`API/Models/blogModel.js`)
- `title` (String, required, unique)
- `content` (String, required, min 75, max 600)
- `author` (String, required)
- `authorID` (String)
- `category` (String, required)
- `image` (String, required)
- `likes` (Array, default `[]`)
- `reviews` (Array of `commentSchema`: `name`, `comment`, `user` ref `Users`, `replies` array of `repliesSchema`)
- `timestamps`: `createdAt`, `updatedAt`

## Available npm Scripts

### Backend (`API/package.json`)
- `npm start` — Starts the backend with `nodemon app.js`.

### Frontend (`clients/package.json`)
- `npm start` — Starts the React development server on port 3000.
- `npm run build` — Builds the React app for production into `clients/build/`.
- `npm test` — Runs the Jest test runner.
- `npm run eject` — Ejects Create React App configuration.

## Troubleshooting

- **`options.allowedHosts[0] should be a non-empty string` when starting frontend**:
  Run `$env:DANGEROUSLY_DISABLE_HOST_CHECK="true"` in PowerShell before `npm start`.
- **MongoDB connection warning or timeout**:
  Ensure `API/.env` exists and `MONOGO_URL` is set to a valid MongoDB connection string.
- **API requests failing from frontend**:
  Verify the backend is running on port `1232` to match `"proxy": "http://localhost:1232/api/"` in `clients/package.json`.

## Project Status

Local development setup is verified: both backend (`http://localhost:1232`) and frontend (`http://localhost:3000`) start successfully. A valid MongoDB connection string in `API/.env` is required for database operations.

## Author

**Swayam Mengle**
