# 💬 Real-Time Chat Application

A full-stack **real-time messaging platform** that allows users to communicate instantly through one-to-one and group conversations. The application uses **Socket.IO** to provide real-time communication without requiring users to refresh the page.

🔗 **Live Demo:** https://realtime-chat-app-a8yf.onrender.com

📂 **GitHub Repository:** https://github.com/AMAN-7779/real-time-chat-app

---

## 📌 About the Project

This project is a **full-stack real-time chat application** developed to understand and implement real-time communication in modern web applications.

The application allows users to create accounts, log in, communicate with other users, and exchange messages instantly. The backend handles communication and data persistence, while **Socket.IO** enables messages and user-status updates to be delivered in real time.

The main goal of this project was to gain practical experience in building a complete full-stack application and understanding how real-time communication works between clients and servers.

Through this project, I strengthened my understanding of:

* Full-stack web application development
* Real-time communication using Socket.IO
* REST API development
* Client-server architecture
* Authentication and authorization
* Database integration
* React-based frontend development
* Backend development with Node.js and Express.js
* Deployment of full-stack applications

---

## 📋 Internship Information

This project was developed as part of my **Full Stack Web Development Internship** at **Codtech IT Solutions Private Limited**.

* **Organization:** Codtech IT Solutions Private Limited
* **Internship Domain:** Full Stack Web Development
* **Intern ID:** **CITS3407**
* **Duration:** **8 Weeks**

Through this internship, I gained hands-on experience in developing full-stack web applications, working with frontend and backend technologies, integrating databases, implementing real-time communication, and deploying web applications.

---

## 🚀 Features

* 🔐 **User Signup and Login**
* 💬 **Real-time messaging**
* 👥 **One-to-one chat**
* 👨‍👩‍👧‍👦 **Group chat**
* 🟢 **Online/Offline user status**
* 🕒 **Message timestamps**
* 📱 **Responsive design**
* ⚡ **Instant message delivery without page refresh**
* 🔄 **Real-time communication using Socket.IO**
* 💾 **Persistent message storage using MongoDB**

---

## 🛠️ Tech Stack

### Frontend

* React.js
* Tailwind CSS
* JavaScript
* HTML
* CSS

### Backend

* Node.js
* Express.js

### Database

* MongoDB

### Real-Time Communication

* Socket.IO

### Tools & Deployment

* Git
* GitHub
* VS Code
* Render

---

## ⚙️ How It Works

The application follows a **client-server architecture**, where the frontend communicates with the backend and Socket.IO handles real-time events.

### 💬 Message Flow

```text
User
  │
  │ Sends Message
  ▼
React Frontend
  │
  │ Socket.IO
  ▼
Node.js + Express Server
  │
  ├── Stores Message
  │
  └── Emits Real-Time Event
          │
          ▼
      Other User
```

### Step-by-Step

1. A user logs into the application.
2. The user selects another user or a group.
3. The user sends a message.
4. The frontend sends the message to the backend using Socket.IO.
5. The server receives and processes the message.
6. The message is stored in MongoDB.
7. Socket.IO emits the message to the intended recipient or group.
8. The recipient receives the message instantly without refreshing the page.

This demonstrates how **real-time communication** can be implemented in a modern full-stack web application.

---

## 📂 Project Structure

```text
real-time-chat-app/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── socket/
│   ├── server.js
│   ├── package.json
│   └── ...
│
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/AMAN-7779/real-time-chat-app.git
```

### 2. Go to the Project Folder

```bash
cd real-time-chat-app
```

### 3. Setup Backend

```bash
cd backend
npm install
npm run dev
```

### 4. Setup Frontend

Open a new terminal:

```bash
cd frontend
npm install
npm run dev
```

### 5. Open the Application

Open the local development URL provided by Vite in your browser.

---

## 🌐 Deployment

The application is deployed using **Render**.

### 🔗 Live Application

https://realtime-chat-app-a8yf.onrender.com

### 📂 Source Code

https://github.com/AMAN-7779/real-time-chat-app

---

## 📸 Screenshots

### 🔐 Authentication

<img width="1851" height="888" alt="Chat Application Authentication" src="https://github.com/user-attachments/assets/b71e307c-ad98-4c95-9fa1-ca0c47bdf13c" />

### 💬 Chat Interface

<img width="1863" height="896" alt="Chat Application" src="https://github.com/user-attachments/assets/dbe0fff1-967d-4a50-bb5b-c3cafccb9303" />

### 👥 Chat / User Interface

<img width="1779" height="880" alt="Chat Application Interface" src="https://github.com/user-attachments/assets/dc825f67-60e3-44fe-999b-6e495e42d7fe" />

### 📱 Responsive Interface

<img width="1719" height="779" alt="Responsive Chat Application" src="https://github.com/user-attachments/assets/bcbba385-2bb3-4842-8716-e5219cd23b15" />

---

## 🧠 What I Learned

While developing this project, I gained practical experience in designing, developing, and deploying a complete full-stack application.

### Technical Learnings

* Building reusable React components
* Creating responsive user interfaces
* Managing frontend application state
* Creating REST APIs using Express.js
* Connecting Node.js applications with MongoDB
* Implementing real-time communication using Socket.IO
* Understanding WebSocket-based communication
* Handling user authentication
* Designing client-server communication
* Working with asynchronous JavaScript
* Managing real-time events
* Debugging frontend and backend issues
* Using Git and GitHub for version control
* Deploying full-stack applications

---

## 💡 Future Improvements

The application can be extended with several additional features:

* 📁 File and image sharing
* 🔔 Push notifications
* 📹 Video and audio calling
* 🎙️ Voice messages
* 😀 Emoji and reaction support
* 🔍 Message search
* 🗑️ Message deletion
* ✏️ Message editing
* 👤 User profile customization
* 🔒 Additional security features

---

## 👨‍💻 About Me

Hi, I'm **Aman Rauniyar**, a Computer Science and Engineering student at **NIT Patna** with a strong interest in software development, full-stack development, problem solving, and building practical applications.

I enjoy working across the frontend, backend, databases, APIs, and modern web technologies to build scalable and user-friendly applications.

### 💻 Technical Skills

#### Programming Languages

* C++
* Python
* JavaScript
* TypeScript
* SQL
* C

#### Web Development

* React.js
* Next.js
* Node.js
* Express.js
* Flask
* Redux
* Redux Toolkit
* MERN Stack
* HTML
* CSS
* Tailwind CSS

#### Databases

* MongoDB
* MySQL

#### APIs & Backend

* REST APIs
* JWT Authentication
* NodeMailer
* OpenAI API

#### Tools & Technologies

* Git
* GitHub
* Postman
* VS Code
* Firebase

#### Core Computer Science

* Data Structures & Algorithms
* Object-Oriented Programming
* DBMS
* Operating Systems
* Computer Networks

---

## 📫 Connect With Me

### GitHub

https://github.com/AMAN-7779

### LinkedIn

https://www.linkedin.com/in/aman7779/

---

## ⭐ Support

If you found this project interesting, consider giving the repository a ⭐ on GitHub!

Thank you for checking out my project! 🚀

---

## 👨‍💻 Author

**Aman Rauniyar**

Computer Science & Engineering
**NIT Patna**

🔗 GitHub: https://github.com/AMAN-7779

🔗 LinkedIn: https://www.linkedin.com/in/aman7779/
