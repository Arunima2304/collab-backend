
# ⚡ CollabStudy - Backend Server

This is the backend application for **CollabStudy**, a real-time collaborative study platform. It manages user authentication, PDF file uploads, document sessions, and real-time synchronization between users through WebSockets.

🔗 **Live Server:** [Render Deployment](https://render.com/)

🔗 **Frontend Repository:** [Add Frontend Repository Link](https://github.com/Arunima2304/collab-backend)

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript Runtime |
| Express.js | Backend Framework |
| MongoDB Atlas | Cloud Database |
| Mongoose | MongoDB Object Data Modeling |
| Socket.io | Real-Time Communication |
| JWT | User Authentication |
| Multer | PDF File Upload Handling |
| CORS | Cross-Origin Resource Sharing |
| Helmet | HTTP Security Headers |

---

## 🚀 Key Features

- **📡 Real-Time Collaboration:** Socket.io enables instant synchronization between users.
  - PDF page navigation
  - Highlights and annotations
  - Chat messages
  - Cursor movements

- **🔐 Secure Authentication:** User registration and login using encrypted passwords and JWT-based authentication.

- **📂 Document Management:** PDF uploads through REST APIs using Multer.

- **💾 Persistent Data:** Session information, notes, and chat history are stored in MongoDB.

- **🔄 Real-Time Synchronization:** Changes made by one participant are broadcast to other users in the same study session.

- **🛡️ Security:** CORS configuration and Helmet help protect the backend application.

---

## 🏗️ System Architecture

The backend acts as the central communication layer between the frontend, database, and connected users.

```mermaid
flowchart TD
    A[User 1] --> B[Frontend Application]
    C[User 2] --> B

    B --> D[Express.js Backend]

    D --> E[Authentication - JWT]
    D --> F[REST API Routes]
    D --> G[Socket.io Server]

    F --> H[Multer PDF Upload]
    H --> I[File Storage]

    G <--> J[Real-Time Events]

    E --> K[(MongoDB Atlas)]
    F --> K
    G --> K

    J --> B
```

---

## 🔄 Application Workflow

### 1. User Authentication

Users register or log in through the frontend. The backend validates credentials and generates a JWT token for authenticated requests.

```mermaid
flowchart TD
    A[User] --> B[Register / Login]
    B --> C[Express Authentication Route]
    C --> D[Validate Credentials]
    D --> E{Valid User?}
    E -->|No| F[Return Error]
    E -->|Yes| G[Generate JWT]
    G --> H[Send Token to Frontend]
    H --> I[Access Protected Routes]
```

### 2. PDF Upload and Document Management

Users can upload PDF documents through the backend REST API. Multer handles incoming file uploads, while the backend manages document information.

```mermaid
flowchart TD
    A[User Selects PDF] --> B[Frontend Upload Request]
    B --> C[Express API]
    C --> D[Multer Middleware]
    D --> E{Valid Upload?}
    E -->|No| F[Return Upload Error]
    E -->|Yes| G[Store PDF File]
    G --> H[Save Document Information]
    H --> I[(MongoDB Atlas)]
    I --> J[Return Upload Response]
```

### 3. Real-Time Collaboration

Socket.io maintains communication between users connected to the same study session.

When a participant performs an action, the backend receives the event and broadcasts the relevant update to other participants.

```mermaid
flowchart TD
    A[User 1 Performs Action] --> B[Socket.io Event]
    B --> C[Backend Socket Handler]
    C --> D[Identify Study Session]
    D --> E[Broadcast Event]
    E --> F[User 2 Receives Update]
    E --> G[User 3 Receives Update]
    C --> H[Persist Relevant Data]
    H --> I[(MongoDB Atlas)]
```

### 4. Real-Time Events

The platform supports synchronization of multiple collaborative activities.

```mermaid
flowchart TD
    A[Study Session] --> B[PDF Navigation]
    A --> C[Highlights and Annotations]
    A --> D[Chat Messages]
    A --> E[Cursor Movements]

    B --> F[Socket.io]
    C --> F
    D --> F
    E --> F

    F --> G[Broadcast to Session Participants]
    G --> H[Updated Frontend State]
```

---

## 🔐 Authentication and Security

The backend uses JWT-based authentication to protect authorized routes.

Security-related technologies include:

- **JWT:** Verifies authenticated users.
- **Password Hashing:** Protects stored user passwords.
- **CORS:** Controls cross-origin requests.
- **Helmet:** Adds security-related HTTP headers.
- **Protected Routes:** Restricts access to authorized users.

---

## ⚙️ Environment Variables

Create a `.env` file in the root directory and configure the following variables:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=3001
```

**Important:** Never commit your `.env` file or expose your database credentials and JWT secret in a public repository.

---

## 💻 Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB Atlas account or MongoDB connection string
- Git

### 1. Clone the Repository

```bash
git clone <your-backend-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd <backend-folder-name>
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory and add your MongoDB connection string, JWT secret, and port.

### 5. Start the Server

Use the appropriate command configured in your `package.json`.

For example:

```bash
npm start
```

For development, if a development script is configured:

```bash
npm run dev
```

---

## ☁️ Deployment

The backend server is hosted on **Render**.

Deployment generally involves:

1. Connecting the backend GitHub repository to Render.
2. Configuring the build and start commands.
3. Adding environment variables in the Render dashboard.
4. Deploying the application.
5. Connecting the frontend to the deployed backend URL.

---

## 📁 Project Structure

```text
CollabStudy-Backend/
│
├── routes/          # API routes
├── controllers/     # Request handling logic
├── models/          # Mongoose database models
├── middleware/      # Authentication and other middleware
├── config/          # Database and application configuration
├── uploads/         # Uploaded files (if stored locally)
├── server.js        # Backend entry point
├── package.json
├── .env             # Environment variables (not committed)
└── README.md
```

*Note: Update this structure to match the actual repository directories and filenames.*

---

## 🔮 Future Improvements

- Improved document access control.
- Enhanced collaborative editing capabilities.
- Better file storage and management.
- Additional session management features.
- Improved error handling and monitoring.

---

## 👥 Project

**CollabStudy** – A real-time collaborative study platform designed to make group learning more interactive and synchronized.

🔗 **Backend Repository:** [GitHub Repository](#)

🔗 **Frontend Repository:** [Frontend Repository](
# ⚡ CollabStudy - Backend Server

This is the backend application for **CollabStudy**, a real-time collaborative study platform. It manages user authentication, PDF file uploads, document sessions, and real-time synchronization between users through WebSockets.

🔗 **Live Server:** [Render Deployment](https://render.com/)

🔗 **Frontend Repository:** [Add Frontend Repository Link](#)

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript Runtime |
| Express.js | Backend Framework |
| MongoDB Atlas | Cloud Database |
| Mongoose | MongoDB Object Data Modeling |
| Socket.io | Real-Time Communication |
| JWT | User Authentication |
| Multer | PDF File Upload Handling |
| CORS | Cross-Origin Resource Sharing |
| Helmet | HTTP Security Headers |

---

## 🚀 Key Features

- **📡 Real-Time Collaboration:** Socket.io enables instant synchronization between users.
  - PDF page navigation
  - Highlights and annotations
  - Chat messages
  - Cursor movements

- **🔐 Secure Authentication:** User registration and login using encrypted passwords and JWT-based authentication.

- **📂 Document Management:** PDF uploads through REST APIs using Multer.

- **💾 Persistent Data:** Session information, notes, and chat history are stored in MongoDB.

- **🔄 Real-Time Synchronization:** Changes made by one participant are broadcast to other users in the same study session.

- **🛡️ Security:** CORS configuration and Helmet help protect the backend application.

---

## 🏗️ System Architecture

The backend acts as the central communication layer between the frontend, database, and connected users.

```mermaid
flowchart TD
    A[User 1] --> B[Frontend Application]
    C[User 2] --> B

    B --> D[Express.js Backend]

    D --> E[Authentication - JWT]
    D --> F[REST API Routes]
    D --> G[Socket.io Server]

    F --> H[Multer PDF Upload]
    H --> I[File Storage]

    G <--> J[Real-Time Events]

    E --> K[(MongoDB Atlas)]
    F --> K
    G --> K

    J --> B
```

---

## 🔄 Application Workflow

### 1. User Authentication

Users register or log in through the frontend. The backend validates credentials and generates a JWT token for authenticated requests.

```mermaid
flowchart TD
    A[User] --> B[Register / Login]
    B --> C[Express Authentication Route]
    C --> D[Validate Credentials]
    D --> E{Valid User?}
    E -->|No| F[Return Error]
    E -->|Yes| G[Generate JWT]
    G --> H[Send Token to Frontend]
    H --> I[Access Protected Routes]
```

### 2. PDF Upload and Document Management

Users can upload PDF documents through the backend REST API. Multer handles incoming file uploads, while the backend manages document information.

```mermaid
flowchart TD
    A[User Selects PDF] --> B[Frontend Upload Request]
    B --> C[Express API]
    C --> D[Multer Middleware]
    D --> E{Valid Upload?}
    E -->|No| F[Return Upload Error]
    E -->|Yes| G[Store PDF File]
    G --> H[Save Document Information]
    H --> I[(MongoDB Atlas)]
    I --> J[Return Upload Response]
```

### 3. Real-Time Collaboration

Socket.io maintains communication between users connected to the same study session.

When a participant performs an action, the backend receives the event and broadcasts the relevant update to other participants.

```mermaid
flowchart TD
    A[User 1 Performs Action] --> B[Socket.io Event]
    B --> C[Backend Socket Handler]
    C --> D[Identify Study Session]
    D --> E[Broadcast Event]
    E --> F[User 2 Receives Update]
    E --> G[User 3 Receives Update]
    C --> H[Persist Relevant Data]
    H --> I[(MongoDB Atlas)]
```

### 4. Real-Time Events

The platform supports synchronization of multiple collaborative activities.

```mermaid
flowchart TD
    A[Study Session] --> B[PDF Navigation]
    A --> C[Highlights and Annotations]
    A --> D[Chat Messages]
    A --> E[Cursor Movements]

    B --> F[Socket.io]
    C --> F
    D --> F
    E --> F

    F --> G[Broadcast to Session Participants]
    G --> H[Updated Frontend State]
```

---

## 🔐 Authentication and Security

The backend uses JWT-based authentication to protect authorized routes.

Security-related technologies include:

- **JWT:** Verifies authenticated users.
- **Password Hashing:** Protects stored user passwords.
- **CORS:** Controls cross-origin requests.
- **Helmet:** Adds security-related HTTP headers.
- **Protected Routes:** Restricts access to authorized users.

---

## ⚙️ Environment Variables

Create a `.env` file in the root directory and configure the following variables:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=3001
```

**Important:** Never commit your `.env` file or expose your database credentials and JWT secret in a public repository.

---

## 💻 Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB Atlas account or MongoDB connection string
- Git

### 1. Clone the Repository

```bash
git clone <your-backend-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd <backend-folder-name>
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory and add your MongoDB connection string, JWT secret, and port.

### 5. Start the Server

Use the appropriate command configured in your `package.json`.

For example:

```bash
npm start
```

For development, if a development script is configured:

```bash
npm run dev
```

---

## ☁️ Deployment

The backend server is hosted on **Render**.

Deployment generally involves:

1. Connecting the backend GitHub repository to Render.
2. Configuring the build and start commands.
3. Adding environment variables in the Render dashboard.
4. Deploying the application.
5. Connecting the frontend to the deployed backend URL.

---

## 📁 Project Structure

```text
CollabStudy-Backend/
│
├── routes/          # API routes
├── controllers/     # Request handling logic
├── models/          # Mongoose database models
├── middleware/      # Authentication and other middleware
├── config/          # Database and application configuration
├── uploads/         # Uploaded files (if stored locally)
├── server.js        # Backend entry point
├── package.json
├── .env             # Environment variables (not committed)
└── README.md
```

*Note: Update this structure to match the actual repository directories and filenames.*

---

## 🔮 Future Improvements

- Improved document access control.
- Enhanced collaborative editing capabilities.
- Better file storage and management.
- Additional session management features.
- Improved error handling and monitoring.

---

## 👥 Project

**CollabStudy** – A real-time collaborative study platform designed to make group learning more interactive and synchronized.

🔗 **Backend Repository:** [GitHub Repository](https://github.com/Arunima2304/collab-backend)

🔗 **Frontend Repository:** [Frontend Repository](https://github.com/Arunima2304/collab-frontend)

🔗 **Live Server:** [Render Deployment](https://render.com/)

---
)

