# Getting Started

## Prerequisites

* Node.js and npm: Ensure you have Node.js and npm installed.
* MongoDB: Set up MongoDB (recommended: Amazon DocumentDB).
* AWS Account: Required for hosting and other services.

# Installation

**Clone the Repository**

`git clone https://github.com/ceoumg/yourmdRx.git`
`cd yourmdRx`
`git checkout develop`

**Backend Setup**

Navigate to the backend directory and install dependencies:

`cd backend`
`npm install`

**Create a .env file in the backend directory and add your environment variables:**

`MONGODB_URI=your-mongodb-uri`
`JWT_SECRET=your-secret-key`
`PORT=5000`

**Start the backend server:**

`npm start`
`Frontend Setup`

**Open a new terminal window or tab and navigate to the frontend directory. Install dependencies:**

`cd ../frontend`
`npm install`

**Start the frontend development server:**

`npm start`

### Usage

Once both servers are running, you can navigate to http://localhost:3000 in your browser to access the frontend application. Register or log in to start using the system.