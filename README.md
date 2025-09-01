# 📝 Express Posts App

A simple **CRUD web app** built with **Node.js, Express, and EJS**.  
This app works like a mini blogging platform (or Quora-style app) where users can **create, read, update, and delete posts**.

---

## 🚀 Features
- Create new posts with username & content
- View all posts
- Edit existing posts
- Delete posts
- RESTful routes with method-override
- Templating with **EJS**

---

## 🛠️ Tech Stack
- **Node.js** (server runtime)
- **Express.js** (framework)
- **EJS** (templating engine)
- **UUID** (unique IDs for posts)
- **method-override** (to support PATCH/DELETE in forms)

---

## 📂 Project Structure
```
.
├── index.js          # Main server file
├── package.json
├── package-lock.json
├── views/            # EJS templates
│   ├── index.ejs     # List all posts
│   ├── new.ejs       # Create a new post
│   ├── edit.ejs      # Edit an existing post
│   └── show.ejs      # Show details of a post
├── public/           # Static files (CSS, JS, images)
├── .gitignore
├── README.md

```

---

## ▶️ How to Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/express-posts-app.git
   cd express-posts-app
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the server:
   ```bash
   node index.js
   ```
   The app will run at **http://localhost:8080/posts**

---

## 📸 Screenshots
(Add screenshots or GIFs of the app here)

---

## 📜 License
This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.
