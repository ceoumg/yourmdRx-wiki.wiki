# YourmdRx API Documentation

This documentation provides details about the **API endpoints** available in YourmdRx.

## Authentication

### Register

- **URL**: `/api/auth/register`
- **Method**: `POST`
- **Description**: Register a new user.

**Request Body**:

{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "password": "password123"
}

### Response:

{
  "token": "jwt-token"
}

## Login

* URL: /api/auth/login
* Method: POST
* Description: Log in an existing user.

### Request Body:

{
  "token": "jwt-token"
}

## Login

* URL: /api/auth/login
* Method: POST
* Description: Log in an existing user.

### Request Body:

{
  "email": "john.doe@example.com",
  "password": "password123"
}

### Response:

{
  "token": "jwt-token"
}

# Patients

## Create Patient

* URL: /api/patients
* Method: POST
* Headers: x-auth-token: jwt-token
* Description: Create a new patient.

### Request Body:

{
  "name": "Jane Doe",
  "dateOfBirth": "1990-01-01",
  "medicalHistory": "No known allergies."
}

### Response: 

{
  "id": "patient-id",
  "name": "Jane Doe",
  "dateOfBirth": "1990-01-01",
  "medicalHistory": "No known allergies."
}

## Get All Patients

* URL: /api/patients
* Method: GET
* Headers: x-auth-token: jwt-token
* Description: Get all patients.

### Response:

[
  {
    "id": "patient-id",
    "name": "Jane Doe",
    "dateOfBirth": "1990-01-01",
    "medicalHistory": "No known allergies."
  }
]

## Get Patient by ID

* URL: /api/patients/:id
* Method: GET
* Headers: x-auth-token: jwt-token
* Description: Get a patient by ID.

### Response:

{
  "id": "patient-id",
  "name": "Jane Doe",
  "dateOfBirth": "1990-01-01",
  "medicalHistory": "No known allergies."
}

## Update Patient by ID

* URL: /api/patients/:id
* Method: PUT
* Headers: x-auth-token: jwt-token
* Description: Update a patient by ID.

### Request Body:

{
  "name": "Jane Doe",
  "dateOfBirth": "1990-01-01",
  "medicalHistory": "Updated medical history."
}

### Response:

{
  "id": "patient-id",
  "name": "Jane Doe",
  "dateOfBirth": "1990-01-01",
  "medicalHistory": "Updated medical history."
}

## Delete Patient by ID

* URL: /api/patients/:id
* Method: DELETE
* Headers: x-auth-token: jwt-token
* Description: Delete a patient by ID.

### Response:

{
  "msg": "Patient removed"
}

# Prescriptions

## Create Prescription

* URL: /api/prescriptions
* Method: POST
* Headers: x-auth-token: jwt-token
* Description: Create a new prescription.

### Request Body:

{
  "patient": "patient-id",
  "medication": "Ibuprofen",
  "dosage": "200mg",
  "frequency": "Twice a day",
  "startDate": "2023-01-01",
  "endDate": "2023-01-07"
}

### Response:

{
  "id": "prescription-id",
  "patient": "patient-id",
  "medication": "Ibuprofen",
  "dosage": "200mg",
  "frequency": "Twice a day",
  "startDate": "2023-01-01",
  "endDate": "2023-01-07"
}

## Get All Prescriptions

* URL: /api/prescriptions
* Method: GET
* Headers: x-auth-token: jwt-token
* Description: Get all prescriptions.

### Response:

[
  {
    "id": "prescription-id",
    "patient": "patient-id",
    "medication": "Ibuprofen",
    "dosage": "200mg",
    "frequency": "Twice a day",
    "startDate": "2023-01-01",
    "endDate": "2023-01-07"
  }
]

## Get Prescription by ID

* URL: /api/prescriptions/:id
* Method: GET
* Headers: x-auth-token: jwt-token
* Description: Get a prescription by ID.

### Response:

{
  "id": "prescription-id",
  "patient": "patient-id",
  "medication": "Ibuprofen",
  "dosage": "200mg",
  "frequency": "Twice a day",
  "startDate": "2023-01-01",
  "endDate": "2023-01-07"
}

## Update Prescription by ID

* URL: /api/prescriptions/:id
* Method: PUT
* Headers: x-auth-token: jwt-token
* Description: Update a prescription by ID.

### Request Body:

{
  "patient": "patient-id",
  "medication": "Ibuprofen",
  "dosage": "200mg",
  "frequency": "Twice a day",
  "startDate": "2023-01-01",
  "endDate": "2023-01-07"
}

{
  "id": "prescription-id",
  "patient": "patient-id",
  "medication": "Ibuprofen",
  "dosage": "200mg",
  "frequency": "Twice a day",
  "startDate": "2023-01-01",
  "endDate": "2023-01-07"
}

## Delete Prescription by ID

URL: /api/prescriptions/:id
Method: DELETE
Headers: x-auth-token: jwt-token
Description: Delete a prescription by ID.

### Response:

{
  "msg": "Prescription removed"
}

## Recommendations

**Get Medication Recommendations for a Patient**

* URL: /api/recommendations/:patientId
* Method: GET
* Headers: x-auth-token: jwt-token
* Description: Get medication recommendations based on patient history.

### Response:

[
  "Metformin",
  "Insulin"
]


***
# Additional Features to Add

## Medication Search Integration

* Integrate with a drug repository to allow searching for medications while creating prescriptions.
* API endpoint for medication search.

## Search Medications
* URL: /api/medications/search
* Method: GET
* Headers: x-auth-token: jwt-token
* Description: Search for medications.

### Request Parameters:

* query: The search query string.

### Response:

[
  {
    "name": "Ibuprofen",
    "dosageForms": ["tablet", "capsule"],
    "strengths": ["200mg", "400mg", "600mg"]
  },
  ...
]

## Prescription Transmission to Pharmacies

* Implement integration with a pharmacy network for direct transmission of prescriptions.

## Drug Interaction Checks

* Implement checks for drug interactions when adding medications to a prescription.
* API endpoint for checking drug interactions.

## Appointment Scheduling

* Allow patients to schedule appointments with healthcare providers.
* API endpoints for managing appointments.

## Notifications and Reminders

* Implement notifications for patients regarding upcoming appointments or medication reminders.
* API endpoints for managing notifications.

## Telehealth Video Integration

* Integrate video call functionality for telehealth consultations.
* API endpoints for managing video sessions.

## Recommendations

### Get Medication Recommendations for a Patient

- **URL**: `/api/recommendations/:patientId`
- **Method**: `GET`
- **Headers**: `x-auth-token: jwt-token`
- **Description**: Get medication recommendations based on patient history and check for drug interactions.

### **Response**:

`[`
  `"Metformin",`
  `"Insulin"`
`]`

## Blockchain

### Create Prescription on Blockchain

- **URL**: `/api/blockchain/prescriptions`
- **Method**: `POST`
- **Description**: Create a new prescription on the blockchain.

**Request Body**:

{
  "patient": "0x1234567890abcdef1234567890abcdef12345678",
  "medication": "Ibuprofen",
  "dosage": "200mg",
  "frequency": "Twice a day",
  "startDate": "1622505600",
  "endDate": "1623110400"
}

### Response:

`{`
  `"msg": "Prescription created on blockchain"`
`}`

## Get Prescription from Blockchain

* URL: /api/blockchain/prescriptions/:id
* Method: GET
* Description: Get a prescription from the blockchain by ID.

### Response:

`{`
  `"id": "1",`
  `"patient": "0x1234567890abcdef1234567890abcdef12345678",`
  `"medication": "Ibuprofen",`
  `"dosage": "200mg",`
  `"frequency": "Twice a day",`
  `"startDate": "1622505600",`
  `"endDate": "1623110400"`
`}`



