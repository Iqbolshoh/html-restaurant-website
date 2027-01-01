# 🍽️ Gourmet — HTML Restaurant Website

A one-page landing site for **Gourmet**, a fictional fine-dining restaurant. 🍷 It has a full-screen hero, an "Our Story" block, a signature menu with prices, a photo gallery, guest reviews, a table-booking form and a footer with contacts and opening hours. Light and dark themes are included. 🌙

One `index.html` file: **HTML + Tailwind CSS (CDN) + a little vanilla JavaScript.** No build step. ⚡

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Font_Awesome-339AF0?style=for-the-badge&logo=fontawesome&logoColor=white" alt="Font Awesome">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🧭 Page Sections](#-page-sections)
- [🚀 Getting Started](#-getting-started)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 🖼️ **Full-screen hero** with a dark photo overlay and two calls to action: *View Menu* and *Book a Table*.
- 👨‍🍳 **Our Story** block with a dish photo, three highlights and a "years of excellence" badge.
- 📋 **Signature menu:** six dish cards with photo, name, price and a short description.
- 🗂 **Category filter:** *All*, *Starters*, *Main Course* and *Desserts* tabs show only the matching dishes.
- 📷 **Gallery** of four restaurant photos with a soft zoom on hover.
- ⭐ **Guest reviews** with star ratings.
- 📅 **Table-booking form:** name, phone, date, time, number of guests and special requests. Required fields are checked in the browser, past dates can't be picked, and a personal confirmation card replaces the form after sending.
- 🌙 **Light / dark theme:** follows the system setting on the first visit, the choice is saved in `localStorage`.
- 📱 **Responsive:** a hamburger menu on phones, one-column cards at 390 px.
- 🎞️ **Scroll animations:** sections fade in as they enter the screen (`IntersectionObserver`), plus a *back to top* button.

## 📸 Screenshots

### 🖥 Desktop

| Hero (light) | Hero (dark) |
| :---: | :---: |
| ![Hero, light theme](./screenshots/hero.webp) | ![Hero, dark theme](./screenshots/hero-dark.webp) |

| Our Story | Gallery |
| :---: | :---: |
| ![Our Story section](./screenshots/about.webp) | ![Gallery section](./screenshots/gallery.webp) |

| Signature menu (light) | Signature menu (dark) |
| :---: | :---: |
| ![Menu, light theme](./screenshots/menu.webp) | ![Menu, dark theme](./screenshots/menu-dark.webp) |

| Menu filter: Main Course | Menu filter: Desserts |
| :---: | :---: |
| ![Main Course tab selected](./screenshots/menu-main.webp) | ![Desserts tab selected](./screenshots/menu-desserts.webp) |

| Guest reviews | Book a table |
| :---: | :---: |
| ![Reviews section](./screenshots/testimonials.webp) | ![Reservation form](./screenshots/reservation.webp) |

| Empty form sent: required-field hint | Booking confirmed |
| :---: | :---: |
| ![Required field hint](./screenshots/reservation-invalid.webp) | ![Booking confirmation card](./screenshots/reservation-success.webp) |

**Footer with contacts and hours**

![Footer](./screenshots/footer.webp)

### 📱 Mobile (390 px)

| Hero | Open menu | Dishes | Booking form |
| :---: | :---: | :---: | :---: |
| ![Mobile hero](./screenshots/mobile-hero.webp) | ![Mobile navigation open](./screenshots/mobile-nav.webp) | ![Mobile menu cards](./screenshots/mobile-menu.webp) | ![Mobile booking form](./screenshots/mobile-reservation.webp) |

## 🧭 Page Sections

| Anchor | Section |
| --- | --- |
| `#home` | 🏠 Hero |
| `#about` | 👨‍🍳 Our Story |
| `#menu` | 📋 Signature menu |
| `#gallery` | 📷 Gallery |
| `#testimonials` | ⭐ Guest reviews |
| `#reservation` | 📅 Book a table |
| `#contact` | 📍 Footer: address, phone, e-mail, hours |

## 🚀 Getting Started

```bash
git clone https://github.com/Iqbolshoh/html-restaurant-website.git
cd html-restaurant-website
```

Then either:

- 🖱 open `index.html` in your browser, or
- 🐍 serve the folder: `python3 -m http.server 8000` and visit <http://localhost:8000>, or
- 🧩 use the **Live Server** extension in VS Code.

An internet connection is needed: Tailwind CSS, Font Awesome, Google Fonts and the photos (Unsplash) load from CDNs.

## 🗂 Structure

```
html-restaurant-website/
├── index.html      # the whole site: markup, Tailwind config, custom CSS and JS
├── screenshots/    # images used in this README
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

- 🧱 **HTML5**, one page with anchor navigation.
- 🎨 **Tailwind CSS** (Play CDN) with a custom config: orange `primary` color, `darkMode: 'class'`, a fade-in-up animation.
- ⚙️ **Vanilla JavaScript:** theme toggle, mobile menu, menu category filter, back-to-top button, scroll animations, booking form handler.
- 🔣 **Font Awesome 6** icons, **Playfair Display** + **Inter** fonts.

## 🤝 Contributing

Contributions are welcome! 💡 A few ideas:

- 🗺 an embedded map in the footer;
- 🌍 Uzbek and Russian versions of the page;
- 📨 sending the booking form to a real backend or a Telegram bot.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-idea`.
3. Commit, push and open a pull request.

## 📄 License

[MIT](LICENSE) © 2026 Iqbolshoh Ilhomjonov. Photos: [Unsplash](https://unsplash.com).

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
