# 🚀 Professional Node.js + Express Boilerplate

An industry-standard, scalable **boilerplate architecture** for building Node.js RESTful APIs. It implements standard architectural patterns including routers, controllers, services, database configurations, and global middlewares.

---

## ✨ Features & Architecture
* **Strict Folder Architecture**: Clean separation of concerns with controllers handling routing targets, models defining schemas, and routes managing entrypoints.
* **Prettier & ESLint Mapped**: Out-of-the-box styling consistency with pre-configured rules.
* **Database Integration**: MongoDB connection configured using Mongoose out of the box.
* **Secure Environment Handling**: Built around `dotenv` configuration scopes.

---

## 📁 Structure Tree
```
├── src/
│   ├── db/            # Database initialization scripts
│   ├── controllers/   # Route controller handlers
│   ├── models/        # Database mongoose schemas
│   ├── routes/        # App router configurations
│   ├── utils/         # Helper functions & custom wrappers
│   ├── app.js         # Core express configurations
│   └── index.js       # App entrypoint listener
├── .env.example       # Schema environment structure
├── .prettierrc        # Code styling settings
└── package.json       # Dependencies and npm scripts
```

---

## 🚀 Quick Start
1. Clone the repo and install packages:
   ```bash
   npm install
   ```
2. Configure your `.env` file with your MongoDB URL and server port.
3. Start the hot-reloading development server:
   ```bash
   npm run dev
   ```
