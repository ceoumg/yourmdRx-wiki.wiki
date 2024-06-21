# Developer Guide

This guide provides technical details for developers contributing to YourmdRx.

## Project Structure

The project is structured as follows:

## Project Structure

The project is structured as follows:

## Frontend:

### React.js Components:
* Home
* Login
* Register
* Dashboard
* Patients
* Prescriptions
* CreatePatient
* CreatePrescription
* API Calls: These components interact with the backend via API calls.

## Backend:

### Node.js and Express.js:
**Routes:**
* auth
* patients
* prescriptions
* recommendations
* drugs
* Middleware: Authentication middleware to secure routes.

## Database:

* MongoDB: Storing user, patient, and prescription data.

**Integration with RxNorm:**

* Drug Information Retrieval: API calls to RxNorm for drug data.

**Prescription Transmission:**

* External API: Transmitting prescriptions to pharmacies.

**Environment Variables Configuration (.env):**

* Contains sensitive information like database URI, JWT secret, and API tokens.

**Deployment on AWS:**

* EC2: Hosting the backend server.
* S3: Hosting the frontend application.
* DocumentDB: MongoDB-compatible database.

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
