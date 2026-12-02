# 🚀 react-vite-express-backend

A complete full-stack example showing how to connect a **React (Vite) frontend** to an **Express.js backend** using **Axios**.  
This project demonstrates API communication, CORS setup, proxy usage, and a clean folder structure ideal for learning full-stack development.

---

## 📂 Project Structure

react-vite-express-backend/
│── backend/ # Express.js API
│ ├── server.js
│ ├── package.json
│ └── node_modules/
│
└── frontend/ # React + Vite frontend
├── src/
├── public/
├── package.json
└── vite.config.js

Copy code

---

## 🛠️ Technologies Used

### **Frontend**
- React (Vite)
- Axios
- JavaScript (ES6+)

### **Backend**
- Node.js
- Express.js
- CORS middleware

---

## 🔌 API Route Example (Express Backend)

```js
app.get("/api/message", (req, res) => {
    res.json({ message: "Hello from Express API!" });
});
Backend runs at:

Copy code
http://localhost:5000
🔗 Axios API Call Example (React Frontend)
jsx
Copy code
useEffect(() => {
  axios.get("/api/message")
    .then((res) => setMsg(res.data.message))
    .catch((err) => console.error(err));
}, []);
Vite proxy allows calling API without CORS issues.

⚙️ Vite Proxy Setup (frontend/vite.config.js)
js
Copy code
export default {
  server: {
    proxy: {
      "/api": "http://localhost:5000"
    }
  }
};
This automatically forwards all /api/... calls to the backend.

🚀 How to Run Locally
1️⃣ Start Backend
Copy code
cd backend
npm install
node server.js
Backend runs at:
http://localhost:5000

2️⃣ Start Frontend
Copy code
cd frontend
npm install
npm run dev
Frontend runs at:
http://localhost:5173

🎯 What You Learn From This Project
Connecting frontend (React) to backend (Express)

Axios API requests

Handling CORS

Using Vite dev proxy for backend communication

Full-stack folder structure

JSON responses from Node.js API

Running backend + frontend together

⭐ If you like this project, give it a star!
It helps others discover it and supports the project. 😊

📬 Author
emran692
GitHub: https://github.com/emran692

Copy code

---

If you want, I can also:

✔ Add a project banner  
✔ Add a screenshot section  
✔ Add install badges (React, Node, Express, Vite)  
✔ Add advanced documentation  

Just tell me!





