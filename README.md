# 💬 GossipFlow — Real-Time Social Messaging & Community Network

<div align="center">

![GossipFlow Banner](https://img.shields.io/badge/GossipFlow-Real--Time_Social_Platform-06B6D4?style=for-the-badge&logo=react&logoColor=white)

**A secure, modern full-stack social discussion and messaging platform built with Node.js, Express, MongoDB, React, Tailwind CSS v4, and Radix UI.**

[![React](https://img.shields.io/badge/React-19_/_TypeScript-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-REST_API-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-Backend_Engine-black?style=flat-square)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_ODM-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4_Engine-06B6D4?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Radix UI](https://img.shields.io/badge/Radix_UI-Accessible_Primitives-black?style=flat-square)](https://www.radix-ui.com/)
[![JWT](https://img.shields.io/badge/Auth-JWT_in_HTTP--Only_Cookie-pink?style=flat-square)](https://jwt.io/)

</div>

---

## 📖 Overview

**GossipFlow** is a modern full-stack social communication and chat application engineered for frictionless connection. It provides users with a safe, responsive, and intuitive environment to establish friendships, discover people, send real-time conversation messages, and organize social connections.

The architecture emphasizes **strict separation of concerns** on the backend with clean Controller-Service-Repository boundaries, paired with a modern React frontend leveraging **Tailwind CSS v4** and **Radix UI** primitives for accessibility and lightning-fast rendering.

---

## 🏗️ Architecture & Data Flow

```mermaid
flowchart LR
    Client["React 19 Frontend<br/>(Tailwind v4 / Radix UI / Zustand)"] 
    API["Express REST API<br/>(Router / Middleware / Controller)"]
    DB[("MongoDB Database<br/>(Mongoose Schemas)")]

    Client -->|"Axios (Credentials: true)"| API
    API -->|"authMiddleware (Verify JWT Cookie)"| API
    API -->|"Mongoose Queries"| DB
    
    subgraph Data Models
        U["User"]
        S["Session"]
        FR["FriendRequest"]
        F["Friend"]
        C["Conversation"]
        M["Message"]
    end
    
    DB --- DataModels
```

- **Defensive Authentication Flow**: User authentication is guarded by **cryptographic hashing (bcrypt)** on registration. Authenticated sessions issue JSON Web Tokens (JWT) stored exclusively in **HTTP-only, SameSite=Strict cookies**, completely neutralizing cross-site scripting (XSS) token extraction attacks.
- **Relational Social Graph in NoSQL**: Built using specialized schemas for `User`, `FriendRequest`, `Friend`, `Conversation`, and `Message`, ensuring atomic updates when accepting/declining requests and preventing orphaned conversation threads.
- **State Hydration with Zustand**: Frontend state management is driven by `useAuthStore.ts`, managing user sessions, real-time message queues, and active recipient switching with zero unnecessary React re-renders.

---

## ✨ Key Features

- 🔐 **Secure Authentication**: Registration and login with real-time field validation, password confirmation, and secure cookie lifecycle management.
- 🤝 **Friend Request Lifecycle**: Send, accept, reject, and inspect pending connection requests with bidirectional relationship guarantees.
- 💬 **Conversation Threading**: Seamless chat messaging interface supporting continuous message streams, timestamps, and read states.
- 🔍 **User Discovery**: Search registered users across the platform with instant add-friend triggers.
- 🎨 **Tailwind CSS v4 & Radix UI Design**: High-craft aesthetic featuring glassmorphism cards, fluid input focus states, and accessible dialogs/separators.

---

## 📂 Codebase Structure

```text
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   └── db.js                 # MongoDB connection pool & error listeners
│   │   ├── controllers/
│   │   │   ├── authController.js     # Signup, login, logout & token verification
│   │   │   ├── friendController.js   # Friend request handling & social queries
│   │   │   └── userController.js     # User search, profile updates & directory
│   │   ├── middlewares/
│   │   │   └── authMiddleware.js     # JWT extraction & permission guard
│   │   ├── models/
│   │   │   ├── Conversation.js       # Chat room metadata & participants
│   │   │   ├── Friend.js             # Active friendships map
│   │   │   ├── FriendRequest.js      # Pending / accepted request states
│   │   │   ├── Message.js            # Message content, sender, timestamp
│   │   │   ├── Session.js            # Active session tokens & devices
│   │   │   └── User.js               # User credentials, avatar & profile data
│   │   ├── routes/
│   │   │   ├── authRoute.js
│   │   │   ├── friendRoute.js
│   │   │   └── userRoute.js
│   │   └── server.js                 # Express bootstrap, CORS & cookie parser
│   └── package.json
└── frontend/
    ├── src/
    │   ├── lib/
    │   │   ├── axios.ts              # Pre-configured Axios instance (withCredentials)
    │   │   └── utils.ts              # Class name merging helper (clsx, cva)
    │   ├── pages/
    │   │   ├── SignInPage.tsx        # Responsive login interface
    │   │   ├── SignUpPage.tsx        # Registration with instant validation
    │   │   └── ChatAppPage.tsx       # Main messaging interface & sidebar
    │   ├── services/
    │   │   └── authService.ts        # API client bindings
    │   ├── stores/
    │   │   └── useAuthStore.ts       # Zustand store for user & session state
    │   ├── types/                    # TypeScript interfaces (User, Message, Store)
    │   └── App.tsx                   # Route provider & protected barriers
    ├── tailwind.config.ts
    └── package.json
```

---

## 🚦 Getting Started

### Prerequisites
- Node.js 18+ installed
- MongoDB instance (Local or MongoDB Atlas connection URI)

### Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Khanhbroo/GossipFlow.git
   cd GossipFlow
   ```

2. **Configure Backend:**
   ```bash
   cd backend
   npm install
   ```
   Create a `.env` file inside `backend/`:
   ```env
   PORT=5000
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_super_secret_jwt_key
   CLIENT_URL=http://localhost:5173
   NODE_ENV=development
   ```

3. **Configure Frontend:**
   ```bash
   cd ../frontend
   npm install
   ```
   Create a `.env` file inside `frontend/`:
   ```env
   VITE_API_URL=http://localhost:5000
   ```

4. **Run the Application:**
   - In terminal 1 (Backend):
     ```bash
     cd backend && npm run dev
     ```
   - In terminal 2 (Frontend):
     ```bash
     cd frontend && npm run dev
     ```
   Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 👨‍💻 Author

**Nguyen Quoc Khanh (KhanhBro)**  
- GitHub: [@Khanhbroo](https://github.com/Khanhbroo)  
- Email: [khanhmathias532211@gmail.com](mailto:khanhmathias532211@gmail.com)
