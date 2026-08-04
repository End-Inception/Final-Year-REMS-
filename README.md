Real Estate Management System

A full-stack web application that simplifies property buying, selling, and renting by providing an intuitive platform for users, property owners, and agents.

The application allows users to search properties using advanced filters, view locations on an interactive map, communicate with owners in real time, bookmark favorite properties, and securely manage listings through role-based authentication.

---

## 📌 Features

### 👤 Authentication
- Secure JWT Authentication
- User Registration & Login
- Protected Routes
- Role-Based Authorization

### 🏘️ Property Management
- Create Property Listings
- Update Listings
- Delete Listings
- Upload Multiple Property Images
- Property Details Page

### 🔍 Advanced Search
- Search by Location
- Price Range Filter
- Property Type Filter
- Bedroom Filter
- Real-time Search

### 🗺️ Interactive Maps
- OpenStreetMap Integration
- Property Location Visualization
- Route Navigation
- Nearby Property Exploration

### ❤️ Favorites
- Save Properties
- Remove Saved Properties
- Personalized Favorites Dashboard

### 💬 Real-time Chat
- Instant Messaging using Socket.IO
- Buyer ↔ Seller Communication
- Live Message Updates

### 👤 User Dashboard
- Manage Profile
- Update Personal Information
- Manage Property Listings
- View Saved Properties

### 📱 Responsive Design
- Mobile Friendly
- Tablet Friendly
- Desktop Optimized

---

# 🛠️ Tech Stack

## Frontend

- React.js
- Vite
- JavaScript
- HTML5
- CSS3
- SCSS
- Axios
- React Router

## Backend

- Node.js
- Express.js
- JWT Authentication
- Socket.IO

## Database

- MongoDB Atlas
- Prisma ORM

## Cloud & Services

- Cloudinary (Image Storage)
- OpenStreetMap
- Leaflet.js

## Development Tools

- Git
- GitHub
- VS Code
- Postman
- npm

---

# 🏗️ System Architecture

```
Client (React + Vite)
        │
        ▼
REST APIs (Express.js)
        │
        ▼
 Authentication Middleware
        │
        ▼
 Controllers
        │
        ▼
 Prisma ORM
        │
        ▼
 MongoDB Atlas
```

---

# 📂 Project Structure

```
Real-Estate-Management-System/
│
├── client/          # React Frontend
│
├── api/             # Express Backend
│
├── socket/          # Socket.IO Server
│
├── prisma/          # Prisma Schema
│
├── uploads/
│
├── package.json
│
└── README.md
```

---

# ⚙️ Installation

## Clone the Repository

```bash
git clone https://github.com/yourusername/real-estate-management-system.git
```

```bash
cd real-estate-management-system
```

---

## Install Dependencies

### Root

```bash
npm install
```

### Frontend

```bash
cd client
npm install
```

### Backend

```bash
cd ../api
npm install
```

### Socket Server

```bash
cd ../socket
npm install
```

---

# 🔐 Environment Variables

Create a `.env` file inside the **api** folder.

```env
MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_secret_key

CLOUDINARY_CLOUD_NAME=

CLOUDINARY_API_KEY=

CLOUDINARY_API_SECRET=

CLIENT_URL=http://localhost:5173
```

---

# ▶️ Running the Application

### Terminal 1

```bash
cd client
npm run dev
```

### Terminal 2

```bash
cd api
node app.js
```

### Terminal 3

```bash
cd socket
node app.js
```

---

# 🚀 Future Improvements

- Stripe Payment Integration
- AI-based Property Recommendation
- Property Price Prediction
- Email Notifications
- Push Notifications
- Appointment Scheduling
- Admin Analytics Dashboard
- Virtual Property Tours
- Google OAuth Login

---

# 📸 Screenshots

Add screenshots inside a folder named:

```
screenshots/
```

Example:

```
screenshots/
    home.png
    property-list.png
    property-page.png
    map.png
    chat.png
    dashboard.png
```

Then display them like this:

```markdown
## Home Page

![Home](screenshots/home.png)

## Property Listing

![Listing](screenshots/property-list.png)

## Property Details

![Property](screenshots/property-page.png)

## Map View

![Map](screenshots/map.png)

## Chat

![Chat](screenshots/chat.png)
```

---

# 🔒 Security

- JWT Authentication
- Protected API Routes
- Password Hashing
- Environment Variables
- Role-Based Access Control
- Secure REST APIs

---

# 🌟 Key Highlights

- Full Stack MERN Application
- RESTful API Architecture
- Real-Time Communication using Socket.IO
- Interactive Map Integration
- Cloud Image Storage
- Modular Backend Design
- Responsive UI
- Production-Oriented Folder Structure

---

# 👨‍💻 Author

**Sourashis Das**

LinkedIn: *https://www.linkedin.com/in/sourashis-das-250b53282/*

GitHub: *https://github.com/End-Inception*

---
