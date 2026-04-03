# Personal Notes App

## Abstract
The Personal Notes App is a full-stack web application that enables users to securely create, organize, and manage their personal notes through a modern and responsive interface. The system provides user authentication using JSON Web Tokens (JWT), ensuring that each user can only access and manage their own notes.

The application is built using the MERN stack architecture, with React handling the frontend interface, Node.js and Express powering the backend API, and MongoDB Atlas serving as the cloud-hosted database. The system follows a RESTful architecture and implements secure password hashing, input validation, and environment-based configuration to maintain security and scalability.

Users can perform essential note management operations such as creating, editing, deleting, and viewing notes. Additional productivity features such as search functionality, tagging, pinning important notes, and responsive layouts enhance the user experience.

The application is fully deployed with the frontend hosted on Netlify and the backend hosted on Railway, ensuring public accessibility and production-ready deployment practices. This project demonstrates practical full-stack development skills including authentication systems, API design, database modeling, deployment workflows, and clean software architecture.

## Tech Stack
- **Frontend**: React (Vite), React Router, Axios
- **Backend**: Node.js, Express, Mongoose, JWT, bcryptjs, express-validator
- **Database**: MongoDB Atlas
- **Authentication**: JSON Web Tokens (JWT)

## Directory Structure
- `/backend`: Contains the Node.js Express server.
- `/frontend`: Contains the Vite React application.

## Installation

### 1. Backend Setup
1. Navigate to the `backend` directory: `cd backend`
2. Install dependencies: `npm install`
3. Create a `.env` file based on `.env.example`:
```env
NODE_ENV=development
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
```
4. Start the server: `npm run dev`

### 2. Frontend Setup
1. Navigate to the `frontend` directory: `cd frontend`
2. Install dependencies: `npm install`
3. Start the Vite dev server: `npm run dev`

## Deployment
- **Backend (Railway)**: Railway will automatically build and deploy using the `start` script in `backend/package.json`. Make sure to set environment variables on Railway.
- **Frontend (Netlify)**: Set up Netlify to build the `frontend` directory with command `npm run build` and publish directory `dist`. Remember to configure redirects for React Router (`_redirects` file) and set API endpoints appropriately.

### Bonus Features Included
- Security implementations on API
- Proxy configuration in Vite for seamless dev experience
