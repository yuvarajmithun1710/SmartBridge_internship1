# Online Complaint Registration and Management System

A full-stack MERN (MongoDB, Express.js, React.js, Node.js) web application developed to simplify complaint registration and management. The system enables users to register complaints, monitor their status, and allows administrators to prioritize and update complaints efficiently.

---

##  Project Overview

The Online Complaint Registration and Management System provides a centralized platform where users can submit complaints and track their progress. Administrators can manage complaints by updating their priority and status, ensuring an organized complaint resolution process.

This project was developed as part of a college MERN Stack project.

---

## 🚀 Features

### User Features

* User Registration
* User Login & Logout
* JWT Authentication
* Secure Password Hashing using bcrypt
* Create New Complaint
* View Submitted Complaints
* Delete Own Complaint (only while Pending)
* Persistent Login (Refresh Proof)
* Responsive Material-UI Interface

### Administrator Features

* Administrator Login
* View All Complaints
* Update Complaint Priority

  * Low
  * Medium
  * High
* Update Complaint Status

  * Pending
  * Resolved
  * Dismissed

---

## 🛠️ Technology Stack

### Frontend

* React.js
* Redux
* Axios
* React Router DOM
* Material-UI

### Backend

* Node.js
* Express.js
* JWT Authentication
* bcryptjs

### Database

* MongoDB
* Mongoose

---

## 📂 Project Structure

```
MyMernProject
│
├── Backend
│   ├── controllers
│   ├── middleware
│   ├── models
│   ├── routes
│   ├── index.js
│   └── package.json
│
├── Frontend
│   ├── public
│   ├── src
│   ├── package.json
│   └── ...
│
├── README.md
└── .gitignore
```

---

## ⚙️ Software Requirements

* Node.js v18+
* npm v8+
* MongoDB Community Server
* MongoDB Compass (Optional)
* Visual Studio Code
* Git
* GitHub

---

## 💻 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

---

### 2. Navigate to the Project

```bash
cd MyMernProject
```

---

### 3. Install Backend Dependencies

```bash
cd Backend/Backend
npm install
```

---

### 4. Install Frontend Dependencies

```bash
cd ../../Frontend
npm install
```

---

### 5. Start MongoDB

Ensure the MongoDB service is running.

Windows (PowerShell as Administrator):

```powershell
Start-Service MongoDB
```

---

### 6. Start Backend

```bash
cd Backend/Backend
npm start
```

Server runs at:

```
http://localhost:5000
```

---

### 7. Start Frontend

Open another terminal.

```bash
cd Frontend
npm start
```

Frontend runs at:

```
http://localhost:3000
```

---

## 🔐 Authentication

Passwords are securely hashed using bcrypt before storing them in MongoDB.

Authentication is implemented using JSON Web Tokens (JWT).

Only authenticated users can create complaints.

Administrative actions are restricted to administrator accounts.

---

## 🗄️ Database Collections

### Users

Stores:

* Name
* Email
* Password (Hashed)
* Administrator Role

### PostMessages (Complaints)

Stores:

* Complaint Title
* Description
* Address
* Tags
* Complaint Status
* Complaint Priority
* Creator Information

---

## 🔮 Future Improvements

The following features are planned for future development:

* Edit Complaint
* Complaint Categories
* Complaint Search & Filter
* Feedback System
* Admin Dashboard
* Dashboard Statistics
* Email Notifications
* Real-time Chat

---

## 👨‍💻 Author

**Yuvaraj Mithun**

APSCHE-SmartBridge Internship MERN Stack Project.

---

## 📄 License

This project is developed for educational and academic purposes.
