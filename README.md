# 🎓 DSM FATEC Website

Website that presents the Multiplatform Software Development (DSM) degree program at FATEC Jacareí, with login and sign-up screens.

🔗 **Live site:** [site-dsm-fatec.onrender.com](https://site-dsm-fatec.onrender.com/)

<img src="https://skillicons.dev/icons?i=html,css,nodejs,express" height="40" alt="html, css, nodejs, express">

## ✨ Features

- Home page about the degree program
- Login and sign-up screens (interface only, not connected to a database)
- Custom page for addresses that do not exist (404)
- Responsive layout for desktop and mobile

## 🛠️ Technologies

- **Front-end:** HTML5, CSS3
- **Back-end:** Node.js, Express, dotenv
- **Hosting:** Render

## 🚀 How to run

You need [Node.js](https://nodejs.org/) 18 or later.

```bash
git clone https://github.com/fernandafonseca-dev/site-dsm-fatec.git
cd site-dsm-fatec
npm install
```

Create a `.env` file in the project folder:

```env
PORT=3001
```

Start the application and open `http://localhost:3001`:

```bash
npm start
```

## 🧭 Pages

| Route | Page |
|:--|:--|
| `/` | Home |
| `/login` | Login |
| `/cadastro` | Sign-up |

## 📁 Structure

```text
site-dsm-fatec/
├── public/
│   ├── assets/      # CSS and images
│   └── pages/       # HTML pages
└── server.js        # Express server
```

## 👩‍💻 Author

**Fernanda Fonseca** · [GitHub](https://github.com/fernandafonseca-dev) · [LinkedIn](https://www.linkedin.com/in/fernanda-fonseca-37b9893b6/) · [Portfolio](https://fatec-jacarei-dsm-portfolio.github.io/ra2581392613004/)
