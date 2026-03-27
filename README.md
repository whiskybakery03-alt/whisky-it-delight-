# 🍰 Sweet Whisk Bakery

Artisanal homemade cakes website — fully client-side, portable on any PC.

---

## 🚀 How to Run (Pick ONE method)

### ✅ Method 1 — VS Code Live Server (EASIEST, Recommended)

1. Open this folder in **VS Code**
2. Install the **Live Server** extension (VS Code will prompt you automatically — just click Install)
3. Right-click `index.html` in the Explorer → **"Open with Live Server"**
4. Browser opens at `http://127.0.0.1:5050` — **done!**

---

### ✅ Method 2 — Python (No extra installs needed if Python is installed)

Open a terminal in this folder and run:

```bash
python -m http.server 5050
```

Then open your browser at: **http://localhost:5050**

---

### ✅ Method 3 — Node.js / npm

```bash
npm run dev
```

Then open your browser at: **http://localhost:5050**

---

## 📁 Project Structure

```
sweet-wkiskyyy/
├── index.html          ← Main page
├── css/style.css       ← All styles
├── js/main.js          ← All logic (cart, auth, orders)
├── products.json       ← Product catalogue
├── assets/images/      ← All product images (local)
├── app.py              ← Flask backend (NOT required for basic use)
├── requirements.txt    ← Python packages (only if using Flask)
├── package.json        ← npm scripts
└── .vscode/
    ├── settings.json   ← Live Server config
    └── extensions.json ← Recommends Live Server
```

---

## ✨ Features

- 🛒 Shopping cart with quantity controls (saved in browser)
- 🔐 User signup / login (stored in browser localStorage)
- 🎂 Custom cake builder with live price calculator
- 📦 Order history and live order tracking
- 🔍 Product filtering by category (Cakes, Snacks, Desserts)
- 📱 Fully responsive — works on mobile and desktop

## ⚠️ Important Notes

- **No backend required** — everything runs client-side using `localStorage`
- **Never open `index.html` directly** as a file (`file://`) — always use a local server (any method above). This is because `products.json` is fetched via `fetch()` which requires HTTP.
- User data (accounts, cart, orders) is stored in your **browser's localStorage** — it resets if you clear browser data.
