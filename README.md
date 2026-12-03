# Lab 3 – Responsive Portfolio Website

**Student:** Yashika Singla
**Course:** BCA (AI & Data Science), 1st Semester
**Lab:** Web Development – Lab 3

## Description

This project upgrades my Lab 2 portfolio using modern CSS. It is built with only HTML5 and CSS3 (no frameworks) and has these sections: Header, Hero, About, Skills, Projects, Contact and Footer.

**Features**
- **Flexbox** – navbar, hero section (text left, round profile photo right), contact form, buttons
- **CSS Grid** – About, Skills (3 columns) and Projects (auto-fit cards) layouts
- **Animations** – color-changing "Full Stack Developer" text, fade-up on sections, floating profile photo
- **Hover effects** – navbar links, buttons, skill cards, project cards, form fields
- **Relative units** – `rem`, `%`, `vw`, `vh` and `clamp()` for fonts, spacing and images
- **Responsive design** – media queries for desktop, tablet and mobile

## Folder Structure

```
Yashika_Portfolio_Lab3/
├── index.html
├── README.md
├── css/
│   └── style.css
└── images/
    └── profile.jpg
```

## How to Run

1. Unzip the folder.
2. Double-click `index.html` – it opens in your browser (Chrome, Edge, Firefox).

## Steps to View Responsive Behavior

1. Open `index.html` in Google Chrome.
2. Press `F12` (or right-click → Inspect) to open Developer Tools.
3. Click the **device toolbar** icon (or press `Ctrl + Shift + M`).
4. Drag the width or pick a device and check the layout at each breakpoint.

**Breakpoints tested**

| Screen | Width | What changes |
|---|---|---|
| Desktop | above 992px | Hero text left + image right, Skills in 3 columns, About in 2 columns |
| Tablet | 992px and below | Skills in 2 columns, About paragraphs stack |
| Mobile | 768px and below | Hero stacks (text above image) and centers |
| Small mobile | 600px and below | Navbar stacks, Skills and Projects in 1 column |

## Technologies Used

HTML5, CSS3 (Flexbox, Grid, Animations, Media Queries), Google Fonts (Poppins)
