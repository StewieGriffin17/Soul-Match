# SoulMatch 💖

**SoulMatch** is a modern dating web application that connects people based on their preferences. Built with a fast, responsive frontend using Vite, React, and Tailwind CSS, SoulMatch offers a visually appealing and user-friendly interface.

## 🚀 Features

- Beautiful landing and match pages
- Browse user profiles with images
- Responsive design optimized for mobile and desktop
- Avatar-based profile selection
- Real-time updates with WebSockets
- Secure authentication

## 🛠️ Tech Stack

### **Frontend**
- **React** – JavaScript UI library
- **Vite** – Build tool for fast development
- **Tailwind CSS** – Utility-first CSS framework
- **React Router** – Client-side routing
- **Axios** – HTTP requests
- **Zustand** – Lightweight state management
- **React Spring** – Animation library
- **Socket.IO Client** – Real-time communication
- **React Tinder Card** – Swipeable cards like Tinder
- **Emoji Picker React** – Emoji selection component
- **React Hot Toast** – Toast notifications
- **Lucide React** – Icon library

### **Backend**
- **Express.js** – Web framework for Node.js
- **MongoDB + Mongoose** – NoSQL database and ODM
- **Socket.IO** – WebSocket library for real-time features
- **Cloudinary** – Cloud image storage and delivery
- **JWT (jsonwebtoken)** – Authentication
- **bcryptjs** – Password hashing
- **dotenv** – Environment variable management
- **CORS & Cookie-Parser** – Middleware for cookies and cross-origin requests

## 📦 Folder Structure

```
SoulMatch/
├── api/                 # Backend source code
├── client/              # Frontend source code
│   ├── public/          # Static assets like images
│   ├── src/             # React components and logic (not fully shown here)
│   ├── index.html       # HTML entry point
│   └── vite.config.js   # Vite configuration
├── .gitignore
├── package.json         # Root-level package file
└── README.md           
```

## 🖼️ Screenshots

### Landing Page

 <img src="/client/src/assets/home.png"/>

### Auth Page

<table>
 <tr>
   <td> <img  src="/client/src/assets/login.png"/></td>
   <td> <img src="/client/src/assets/signup.png"/></td>
 
 </tr> 
</table>

### Home Page

 <img src="/client/src/assets/profile.png"/>

### Profile Update Page

 <img src="/client/src/assets/update_profile.png"/>

### Real Time Conversation

<img src="/client/src/assets/msg.png"/>

## 🧑‍💻 Getting Started

### Prerequisites

- Node.js (v16+ recommended)
- npm

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/SoulMatch.git
cd SoulMatch/client

# Install dependencies
npm install
```

### Running the Application

```bash
# Start the development server
npm run dev
```

Then open your browser at [http://localhost:5173](http://localhost:5173).

### Live Link 
https://soul-match.onrender.com/

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

@Anowarul_Asif
