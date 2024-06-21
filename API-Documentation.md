# API Documentation

This documentation provides details about the API endpoints available in YourmdRx.

## Authentication

### Register

URL: /api/auth/register
Method: POST
Description: Register a new user.

**Request Body:**

`{`
  `"name": "John Doe",`
  `"email": "john.doe@example.com",`
  `"password": "password123"`
`}`
`Response:`
`json`
`Copy code`
`{`
  `"token": "jwt-token"`
`}`

### Login

URL: /api/auth/login
Method: POST
Description: Log in an existing user.

**Request Body:**

`{`
  `"email": "john.doe@example.com",`
  `"password": "password123"`
`}`

**Response:**

`{`
  `"token": "jwt-token"`
`}`

### Patients

Create Patient
URL: /api/patients
Method: POST
Headers: x-auth-token: jwt-token
Description: Create a new patient.

Request Body:
json
Copy code
{
  "name": "Jane Doe",
  "dateOfBirth": "1990-01-01",
  "medicalHistory": "No known allergies."
}\

**Response:**

{
  "id": "patient-id",
  "name": "Jane Doe",
  "dateOfBirth": "1990-01-01",
  "medicalHistory": "No known allergies."
}

### Get All Patients

URL: /api/patients
Method: GET
Headers: x-auth-token: jwt-token
Description: Get all patients.

**Response:**

`[`
  `{`
    `"id": "patient-id",`
    `"name": "Jane Doe",`
    `"dateOfBirth": "1990-01-01",`
    `"medicalHistory": "No known allergies."`
  `}`
`]`

**Get Patient by ID**

URL: /api/patients/:id
Method: GET
Headers: x-auth-token: jwt-token
Description: Get a patient by ID.

**Response:**

`{`
  `"id": "patient-id",`
  `"name": "Jane Doe",`
  `"dateOfBirth": "1990-01-01",`
  `"medicalHistory": "No known allergies."`
`}`

### Update Patient by ID

URL: /api/patients/:id
Method: PUT
Headers: x-auth-token: jwt-token
Description: Update a patient by ID.

**Request Body:**

`{`
  `"name": "Jane Doe",`
  `"dateOfBirth": "1990-01-01",`
  `"medicalHistory": "Updated medical history."`
`}`

**Response:**

`{`
  `"id": "patient-id",`
  `"name": "Jane Doe",`
  `"dateOfBirth": "1990-01-01",`
  `"medicalHistory": "Updated medical history."`
`}`

### Delete Patient by ID

URL: /api/patients/:id
Method: DELETE
Headers: x-auth-token: jwt-token
Description: Delete a patient by ID.

Response:

`{`
  `"msg": "Patient removed"`
`}`

### Prescriptions

Create Prescription
URL: /api/prescriptions
Method: POST
Headers: x-auth-token: jwt-token
Description: Create a new prescription.

**Request Body:**

`{`
  `"patient": "patient-id",`
  `"medication": "Ibuprofen",`
  `"dosage": "200mg",`
  `"frequency": "Twice a day",`
  `"startDate": "2023-01-01",`
  `"endDate": "2023-01-07"`
`}`

**Response:**

`{`
  `"id": "prescription-id",`
  `"patient": "patient-id",`
  `"medication": "Ibuprofen",`
  `"dosage": "200mg",`
  `"frequency": "Twice a day",`
  `"startDate": "2023-01-01",`
  `"endDate": "2023-01-07"`
`}`

### Get All Prescriptions

URL: /api/prescriptions
Method: GET
Headers: x-auth-token: jwt-token
Description: Get all prescriptions.

**Response:**

`[`
  `{`
    `"id": "prescription-id",`
    `"patient": "patient-id",`
    `"medication": "Ibuprofen",`
    `"dosage": "200mg",`
    `"frequency": "Twice a day",`
    `"startDate": "2023-01-01",`
    `"endDate": "2023-01-07"`
  `}`
`]`

### Get Prescription by ID

URL: /api/prescriptions/:id
Method: GET
Headers: x-auth-token: jwt-token
Description: Get a prescription by ID.

**Response:**

`{`
  `"id": "prescription-id",`
  `"patient": "patient-id",`
  `"medication": "Ibuprofen",`
  `"dosage": "200mg",`
  `"frequency": "Twice a day",`
  `"startDate": "2023-01-01",`
  `"endDate": "2023-01-07"`
`}`

### Update Prescription by ID

URL: /api/prescriptions/:id
Method: PUT
Headers: x-auth-token: jwt-token
Description: Update a prescription by ID.

**Request Body:**

`{`
  `"patient": "patient-id",`
  `"medication": "Ibuprofen",`
  `"dosage": "200mg",`
  `"frequency": "Twice a day",`
  `"startDate": "2023-01-01",`
  `"endDate": "2023-01-07"`
`}`

**Response:**

`{`
  `"id": "prescription-id",`
  `"patient": "patient-id",`
  `"medication": "Ibuprofen",`
  `"dosage": "200mg",`
  `"frequency": "Twice a day",`
  `"startDate": "2023-01-01",`
  `"endDate": "2023-01-07"`
`}`

### Delete Prescription by ID

URL: /api/prescriptions/:id
Method: DELETE
Headers: x-auth-token: jwt-token
Description: Delete a prescription by ID.

**Response:**

`{`
  `"msg": "Prescription removed"`
`}`