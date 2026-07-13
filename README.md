<div align="center">

# ✨ Soumya's Developer Portfolio ✨

### A clean, responsive, single-page portfolio template built with pure HTML, CSS & JS

<br/>

![HTML5](https://img.shields.io/badge/HTML5-393E46?style=for-the-badge&logo=html5&logoColor=E3FDFD)
![CSS3](https://img.shields.io/badge/CSS3-393E46?style=for-the-badge&logo=css3&logoColor=E3FDFD)
![JavaScript](https://img.shields.io/badge/JavaScript-393E46?style=for-the-badge&logo=javascript&logoColor=E3FDFD)
![Typed.js](https://img.shields.io/badge/Typed.js-393E46?style=for-the-badge&logo=javascript&logoColor=E3FDFD)
![Google Fonts](https://img.shields.io/badge/Google_Fonts-393E46?style=for-the-badge&logo=googlefonts&logoColor=E3FDFD)

<br/>

![Responsive](https://img.shields.io/badge/Responsive-Yes-73BCC4?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-73BCC4?style=flat-square)
![Made with](https://img.shields.io/badge/Made%20with-%E2%99%A5-73BCC4?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-73BCC4?style=flat-square)

</div>

<br/>

## 📖 About

This is a **single-page, fully responsive developer portfolio template** designed with a soft teal/blue color palette (no neon, no flashy colors — just clean and professional). It features an animated typing effect, a work experience timeline, and a footer with quick links, all built with **no frameworks or build tools required**.

Perfect for developers, designers, or students who want a lightweight portfolio they can customize in minutes and deploy straight to GitHub Pages.

<br/>

## 🖼️ Preview

| Section | Description |
|---|---|
| 🏠 **Hero** | Name intro with animated typed roles (Web designer / Web developer / UI/UX designer) |
| 💼 **Work Experience** | Horizontal timeline showcasing roles, durations, and descriptions |
| 🔗 **Footer** | Multi-column footer with quick navigation links and copyright |

<br/>

## 🎨 Color Palette

<div align="center">

| Swatch | Hex | Usage |
|---|---|---|
| ![#E3FDFD](https://placehold.co/60x25/E3FDFD/E3FDFD.png) | `#E3FDFD` | Background |
| ![#CBF1F5](https://placehold.co/60x25/CBF1F5/CBF1F5.png) | `#CBF1F5` | Navbar background |
| ![#A6E3E9](https://placehold.co/60x25/A6E3E9/A6E3E9.png) | `#A6E3E9` | Timeline divider lines |
| ![#71C9CE](https://placehold.co/60x25/73BCC4/73BCC4.png) | `#73BCC4` | Buttons |
| ![#393E46](https://placehold.co/60x25/393E46/393E46.png) | `#393E46` | Primary text |
| ![#0D3895](https://placehold.co/60x25/0D3895/0D3895.png) | `#0D3895` | Accent / highlight text |

</div>

<br/>

## ✅ Features

- 📱 **Fully responsive** — adapts gracefully at `1200px` breakpoint (desktop → tablet/mobile layout)
- ⌨️ **Animated typing effect** powered by [Typed.js](https://github.com/mattboldt/typed.js/)
- 🕒 **Work experience timeline** with icons, titles, and descriptions
- 🔤 **Google Fonts** (Poppins) integration
- 🧱 **Zero dependencies / zero build tools** — just open `index.html`
- 🎯 **Easy to customize** — colors, text, images, and links are all clearly separated

<br/>

## 🚀 Getting Started

### 1. Clone the repository

```bash
https://github.com/srsahoo2006-svg/Responsive-Portfolio-template.git
cd Responsive-Portfolio-template 

```

### 2. Open it locally

Just open `index.html` in your browser — no server or build step required.

### 3. Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Under **Source**, select the `main` branch and `/ (root)` folder
4. Your site will be live at `https://<your-username>.github.io/<your-repo-name>/`

<br/>

## 🛠️ Customization Guide

Everything you'll likely want to change is listed below with the exact spot to edit.

### 👤 Personal Info
| What to change | Where |
|---|---|
| Your name | `<span class="purple">Soumya</span>` in `.firstSection` |
| Typed.js role titles | `strings: [...]` array inside the `<script>` at the bottom |
| Profile / hero image | `<img src="/image-01.png">` inside `.rightSection` |
| Resume link | `Download Resume` button — wrap in an `<a href="your-resume.pdf">` |
| GitHub link | `Visit Github` button — wrap in an `<a href="https://github.com/you">` |

### 🧭 Navigation
Update the `<nav>` links inside `<ul>` — currently all point to `/`:
```html
<li><a href="#home">Home</a></li>
<li><a href="#about">About</a></li>
<li><a href="#skills">Skills</a></li>
<li><a href="#projects">Projects</a></li>
<li><a href="#contact">Contact</a></li>
```

### 💼 Work Experience Timeline
Each `.vertical` block inside `.secondSection .box` represents one entry:
```html
<div class="vertical">
    <img class="image-top" src="/your-icon.png">
    <div class="vertical-text">Role Title (Year - Year)</div>
    <div class="vertical-desc">Short description of what you did.</div>
</div>
```
Duplicate this block to add more entries, or delete blocks to have fewer.

### 🎨 Colors & Theme
All colors are defined directly in the `<style>` block — search and replace these variables:
| Value | Purpose |
|---|---|
| `#E3FDFD` | Page background |
| `#CBF1F5` | Navbar background |
| `#0d3895` | Accent/purple text & hover color |
| `#73bcc4` | Button background |
| `#A6E3E9` | Timeline line color |

### 📱 Responsive Breakpoint
The mobile/tablet layout kicks in at `@media screen and (max-width: 1200px)` — adjust this value to change when the layout switches.

### 🔗 Footer
Update the three footer columns (`.footer-second`, `.footer-third`, `.footer-fourth`) with your own links, and change the copyright name/year in `.footer-rights`.

<br/>

## 📁 Project Structure

```
📦 portfolio
 ┣ 📜 index.html      # Main file — structure, styles, and script all in one
 ┣ 🖼️ image-01.png     # Hero/profile image (add your own)
 ┗ 🖼️ *.png            # Timeline icons (add your own)
```

<br/>

## 🧩 Built With

- **HTML5** — semantic structure
- **CSS3** — Flexbox layout, media queries, custom styling
- **JavaScript** — Typed.js for the animated typing effect
- **Google Fonts** — Poppins typeface

<br/>

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

<br/>

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](../../issues) or open a pull request.

<br/>

<div align="center">

### ⭐ If you like this template, consider giving it a star!

Made with 💙 by **Soumya**

</div>
