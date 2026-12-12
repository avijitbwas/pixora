# Pixora | Image Generator

**Pixora** is a responsive AI powered image generation web application built with React, Tailwind CSS, and Vite. It allows users to generate images from text prompts using a REST API. Users can select different AI models, adjust image ratios, view loading states, download generated images, and manage their downloaded gallery, all in one smooth interface.

---

## [Live Demo](https://pixora-g.vercel.app/)

---

---

## Features

- **Order Food** Users can order items (Pizza, Burger, etc.)  
- **Customer Details** Input customer name during order  
- **Order Details Panel** Displays all orders with customer name, quantity, and status  
- **Order Management** Update status (Pending ➝ Delivered)  
- **Delete Orders** Remove unwanted orders  
- **Filter Orders** View:
  - All Orders  
  - Pending Orders  
  - Delivered Orders  
- **Order Summary** – Shows:
  - Total Orders  
  - Pending Orders  
  - Delivered Orders  
- **Real-time Updates** Summary and filters update synchronously with actions  
- **Responsive Design** Works seamlessly on all devices  

---

## Tech Stack

- **React 19**
- **Tailwind CSS 4**
- **Vite**
- **Custom Components**

---

## Folder Structure

```
dine-out
├── src
│   ├── components
│   │   ├── svg
│   │   │   ├── DownArrow.jsx
│   │   │   ├── Funnel.jsx
│   │   │   ├── Minus.jsx
│   │   │   └── Plus.jsx
│   │   ├── orderCard
│   │   │   ├── FilterOrder.jsx
│   │   │   ├── NameInput.jsx
│   │   │   ├── OrderItem.jsx
│   │   │   ├── OrderTable.jsx
│   │   │   └── SummaryCard.jsx
│   │   ├── Header.jsx
│   │   └── OrderMain.jsx
│   ├── assets
│   │   ├── chicken.svg
│   │   ├── hamburger.svg
│   │   ├── logo.svg
│   │   ├── pizza.svg
│   │   └── submarine.svg
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── public
│   └── logo.svg
├── .gitignore
├── eslint.config.js
├── index.html
├── jsconfig.json
├── package-lock.json
├── package.json
├── README.md
└── vite.config.js
```


---

## Dependencies

```json
"dependencies": {
  "@tailwindcss/vite": "^4.1.12",
    "react": "^19.1.1",
    "react-dom": "^19.1.1",
    "tailwindcss": "^4.1.12"
}
```


---

---

## Screenshots

### Full Preview
![Preview](./src/assets/preview/hero.png)

---

## How to Clone, Setup & Run

### Clone the Repository

```bash
git clone https://github.com/avijitbwas/pixora.git
cd dine-out
```

### Install Dependencies
```
npm install
```

### Start Development Server
```
npm run dev
```
### Build for Production
```
npm run build
```
### Preview Production Build
```
npm run preview
```

# Author
# Avijit Biswas
## :mailbox: Reach me out
<p align="left">
<a href="avijit0ae@gmail.com" target="_blank">
  <img align="center" src="https://raw.githubusercontent.com/avijitbwas/assets/refs/heads/main/icons/mail.png" alt="Email" height="35" width="35" />
</a>
<a href="https://www.linkedin.com/in/avijitbwasb" target="_blank">
  <img align="center" src="https://raw.githubusercontent.com/avijitbwas/assets/refs/heads/main/icons/linkedin.png" alt="LinkedIn" height="35" width="35" />
</a>
<a href="https://discord.com/users/avijitbwas" target="_blank">
  <img align="center" src="https://raw.githubusercontent.com/avijitbwas/assets/refs/heads/main/icons/discord.png" alt="Discord" height="35" width="35" />
</a>
<a href="https://x.com/avijitbwas" target="_blank">
  <img align="center" src="https://raw.githubusercontent.com/avijitbwas/assets/refs/heads/main/icons/x.png" alt="X" height="35" width="35" />
</a>
<a href="https://www.instagram.com/avijitbwas" target="_blank">
  <img align="center" src="https://raw.githubusercontent.com/avijitbwas/assets/refs/heads/main/icons/instagram.png" alt="Instagram" height="35" width="35" />
</a>
<a href="https://www.facebook.com/avijitbwas" target="_blank">
  <img align="center" src="https://raw.githubusercontent.com/avijitbwas/assets/refs/heads/main/icons/facebook.png" alt="Facebook" height="35" width="35" />
</a>
</p>