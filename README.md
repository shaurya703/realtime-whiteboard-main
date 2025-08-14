
---

## 🧼 Collaborative Whiteboard App

A **real-time collaborative whiteboard** built with **React**, **Fabric.js**, and **Socket.io**.
Draw freely, undo/redo actions, erase objects, and collaborate live with others — all in your browser.

🎥 **[Demo Video](https://github.com/user-attachments/assets/b2e1bbb1-ab7b-4b99-88fc-e77f687d71d5)**

---

### 🚀 Features

* ✏️ **Freehand Drawing** with Pencil Tool
* 🔄 **Undo & Redo** your actions
* ❌ **Click-to-Erase** individual objects
* 🌐 **Real-Time Collaboration** using Socket.io
* 📱 **Responsive Canvas** — works across devices

---

### 🛠 Tech Stack

* **Frontend:** React, TypeScript, Fabric.js
* **Realtime:** Socket.io
* **Styling:** Bootstrap / Tailwind (optional)

---

### 📦 Installation

```bash
git clone https://github.com/shaurya703/realtime-whiteboard.git
cd realtime-whiteboard
```

---

### ▶️ Running the App

#### 1️⃣ Start Backend (Socket.io Server)

```bash
cd backend
npm install
npm run dev
```

#### 2️⃣ Start Frontend

```bash
cd frontend
npm install
npm run dev
```

#### 3️⃣ Start Keycloak (Authentication)

```bash
cd keycloak
docker-compose up
```

> Make sure the frontend is pointing to the correct WebSocket server (`localhost:PORT`).

---

### 💻 Usage

* Use your mouse (or touch) to **draw freely** on the canvas.
* Click **Undo** or **Redo** to move backward/forward in your changes.
* Toggle **Eraser Mode** to remove objects by clicking them.
* Open multiple tabs or browsers to test **real-time sync**.

---

### 🔮 Upcoming Features

* 💾 Save canvas as **Image/PDF**
* 💬 In-app **Chat** while collaborating
* 📄 Multi-page whiteboards
* 🖌 Brush eraser / drag-to-erase

---

### 📂 Project Structure

```
whiteboard-app/
├── frontend/
│   ├── components/
│   │   └── Whiteboard.tsx
│   ├── utils/
│   │   └── socket.ts
│   ├── App.tsx
│   └── ...
├── backend/
│   └── index.js
├── keycloak/
│   └── docker-compose.yml
├── README.md
└── package.json
```

---

### 🙌 Credits

* [Fabric.js](http://fabricjs.com/) — Canvas abstraction
* [Socket.io](https://socket.io/) — Real-time events
* **Bootstrap/Tailwind** — Styling

---