# Rajat Singh — Personal Portfolio

A modern, responsive portfolio website built with **Astro**, featuring rich animations, 3D CSS effects, and a functional contact form powered by **EmailJS**.

## ✨ Features

- **Hero Section** — Two-column layout with animated 3D wireframe cubes, torus rings, gradient orbs, and a professional portrait with orbiting particle accents
- **About** — Personal introduction with four themed info cards (What I Do, My Passion, My Goals, What Drives Me)
- **Skills** — Technology proficiency showcase
- **Projects** — Highlighted project portfolio
- **Education** — Academic background and coursework
- **Experience** — Professional experience timeline
- **Contact** — Working contact form via EmailJS + social links (GitHub, LinkedIn, Email, Instagram)
- **Responsive Design** — Fully optimised for desktop, tablet, and mobile viewports
- **Smooth Animations** — Scroll-reveal transitions, hover micro-interactions, and 3D entrance animations
- **Dark Theme** — Premium dark UI with glassmorphism cards and gradient accents

## 🛠 Tech Stack

| Layer      | Technology                               |
| :--------- | :--------------------------------------- |
| Framework  | [Astro](https://astro.build/) v6         |
| Styling    | Vanilla CSS (custom properties / tokens) |
| Contact    | [EmailJS](https://www.emailjs.com/)      |
| Deployment | Vercel (or any static host)              |
| Node       | ≥ 22.12.0                                |

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) **≥ 22.12.0**
- npm (bundled with Node.js)

### Installation

```bash
# Clone the repository
git clone https://github.com/RajatSingh117/Portfolio.git
cd Portfolio

# Install dependencies
npm install
```

### Environment Variables

Create a `.env` file in the project root with your EmailJS credentials:

```env
PUBLIC_EMAILJS_PUBLIC_KEY=your_public_key
PUBLIC_EMAILJS_SERVICE_ID=your_service_id
PUBLIC_EMAILJS_TEMPLATE_ID=your_template_id
```

> **Note:** The `.env` file is gitignored and must be created manually for each environment.

### Development

```bash
npm run dev
```

Opens the dev server at **http://localhost:4321**.

### Build & Preview

```bash
# Build for production
npm run build

# Preview the production build locally
npm run preview
```

## 📁 Project Structure

```text
/
├── public/
│   ├── favicon.ico
│   ├── favicon.svg
│   └── professional_photo.jpeg
├── src/
│   ├── components/
│   │   ├── Navbar.astro
│   │   ├── Hero.astro
│   │   ├── About.astro
│   │   ├── Skills.astro
│   │   ├── Projects.astro
│   │   ├── Education.astro
│   │   ├── Experience.astro
│   │   ├── Contact.astro
│   │   └── Footer.astro
│   ├── layouts/
│   │   └── Layout.astro
│   ├── pages/
│   │   └── index.astro
│   └── styles/
│       └── global.css
├── .env                  # EmailJS credentials (gitignored)
├── astro.config.mjs
├── package.json
└── tsconfig.json
```

## 🧞 Commands

All commands are run from the project root:

| Command             | Action                                       |
| :------------------ | :------------------------------------------- |
| `npm install`       | Install dependencies                         |
| `npm run dev`       | Start dev server at `localhost:4321`          |
| `npm run build`     | Build production site to `./dist/`            |
| `npm run preview`   | Preview production build locally              |
| `npm run astro ...` | Run Astro CLI commands (`add`, `check`, etc.) |

## 📬 Contact

- **Email:** rajatwork117@gmail.com
- **GitHub:** [RajatSingh117](https://github.com/RajatSingh117)
- **LinkedIn:** [rajatsingh117](https://www.linkedin.com/in/rajatsingh117/)
- **Instagram:** [rajat_singh117](https://instagram.com/rajat_singh117/)

---
