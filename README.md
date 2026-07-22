# 📝 Keeper App

A simple and elegant note-taking web application built with **React** and **Material UI**, inspired by Google Keep. Users can quickly add notes with a title and content, and delete them with a single click.

![React](https://img.shields.io/badge/React-18-blue)
![MUI](https://img.shields.io/badge/Material--UI-5-purple)
![License](https://img.shields.io/badge/license-MIT-green)

## 🚀 Features

- ➕ Add new notes with a title and content
- ❌ Delete notes instantly
- 💾 Notes are managed with React state (no backend required)
- 🎨 Clean, responsive UI with smooth animations
- 📱 Mobile-friendly layout

## 🛠️ Tech Stack

- **React** (functional components + Hooks)
- **Material UI** (`@mui/material`, `@mui/icons-material`)
- **CSS3** (custom animations and gradients)

## 📂 Project Structure

```
keeper-app/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── App.js
│   │   ├── CreateArea.js
│   │   ├── Header.js
│   │   ├── Footer.js
│   │   └── Note.js
│   ├── index.js
│   └── styles.css
├── package.json
└── README.md
```

## ⚙️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/rahulpawar-o7/keeper-app.git
   cd keeper-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Install Material UI packages** (if not already installed)
   ```bash
   npm install @mui/material @mui/icons-material @emotion/react @emotion/styled
   ```

4. **Run the app**
   ```bash
   npm start
   ```

5. Open [http://localhost:3000](http://localhost:3000) in your browser.

## 🖥️ Usage

1. Type a title and content in the input form at the top.
2. Click the **+** (Fab) button to add the note.
3. Click the **delete** icon on any note card to remove it.

## 📌 Future Improvements

- [ ] Persist notes using `localStorage` or a backend database
- [ ] Add note editing functionality
- [ ] Add search/filter for notes
- [ ] Add dark mode toggle

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/rahulpawar-o7/keeper-app/issues).

## 📄 License

This project is licensed under the [MIT License](LICENSE).

## 👤 Author

**Rahul Pawar**
GitHub: [@rahulpawar-o7](https://github.com/rahulpawar-o7)
