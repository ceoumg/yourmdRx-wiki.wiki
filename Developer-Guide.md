# Developer Guide

This guide provides technical details for developers contributing to YourmdRx.

## Project Structure

The project is structured as follows:

yourmdRx/
├── backend/
│   ├── models/
│   │   ├── User.js
│   │   ├── Patient.js
│   │   ├── Prescription.js
│   │   ├── Medication.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── patients.js
│   │   ├── prescriptions.js
│   │   ├── recommendations.js
│   ├── middleware/
│   │   ├── authMiddleware.js
│   ├── .env
│   ├── package.json
│   ├── server.js
├── frontend/
│   ├── public/
│   │   ├── index.html
│   ├── src/
│   │   ├── components/
│   │   │   ├── Home.js
│   │   │   ├── Login.js
│   │   │   ├── Register.js
│   │   │   ├── Dashboard.js
│   │   │   ├── Patients.js
│   │   │   ├── Prescriptions.js
│   │   │   ├── CreatePatient.js
│   │   ├── index.js
│   │   ├── App.js
│   ├── package.json
├── README.md
├── .gitignore
├── LICENSE

***



# Setting Up the Development Environment

## Prerequisites

* Node.js and npm
* MongoDB

## Backend Setup

**Navigate to the backend directory:**

`cd backend`

**Install dependencies:**

`npm install`

**Create a .env file and add environment variables:**

`MONGODB_URI=your-mongodb-uri`
`JWT_SECRET=your-secret-key`
`PORT=5000`

**Start the backend server:**

`npm start`

## Frontend Setup

**Open a new terminal and navigate to the frontend directory:**

`cd ../frontend`

**Install dependencies:**

`npm install`

**Start the frontend development server:**

`npm start`

## Coding Standards

* Follow JavaScript ES6 standards.
* Use meaningful variable and function names.
* Write comments to explain complex logic.

## Testing

* Write unit tests for all new features.
* Ensure all tests pass before creating a pull request.
