# Police Complaint Portal

A web-based Police Complaint Management System built using Django.  
The application allows citizens to register, submit complaints with evidence, track complaint status, and provide feedback. Police/admin users can verify complaints, classify them as FIR or NCR, reject invalid complaints, update case status, and view feedback.

## Features

### User Module
- User registration and login
- User profile management
- Submit complaints with:
  - Suspect name
  - Complaint type
  - Approximate incident date
  - Incident location
  - Evidence file upload
- Track complaint status
- View submitted complaints
- Submit feedback with star rating and comments

### Police/Admin Module
- Police/admin login
- Dashboard with complaint, user, and feedback counts
- View newly received complaints
- Verify complaint integrity using SHA-256 hash-based validation
- Classify complaint as:
  - FIR
  - NCR
- Reject complaints with reason
- Mark cases as completed
- View user feedback
- Paginated complaint and feedback views

## Tech Stack

- Backend: Django
- Frontend: HTML, CSS, JavaScript, Bootstrap
- Database: MySQL
- File Storage: Django Media Storage
- Hashing: SHA-256 using Python `hashlib`
