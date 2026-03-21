# BYN Siddharth Sai — Portfolio

A personal portfolio website built using HTML and CSS Designed to showcase projects, skills, and a resume in a clean dark-themed layout.

# Deployed Website link

https://siddharthsai218.github.io/portfolio/


---

## Project Structure

```
portfolio/
│
├── index.html              # Home page
├── about.html              # About me + Skills + Resume
├── projects.html           # All projects listing
├── project1.html           # Melofi — Music Streaming App
├── project2.html           # Hodora — City Risk Mapping
├── project3.html           # LyricLounge — Discord Music Bot
├── project4.html           # Circle Accuracy Challenge — Canvas Game
├── project5.html           # TimeTickQuiz — CLI Trivia App
├── contact.html            # Contact form + social links
│
├── common.css              # Shared styles (navbar, buttons, footer)
├── index.css               # Styles for home page only
├── about.css               # Styles for about page only
├── projects.css            # Styles for projects listing page only
├── project-detail.css      # Shared styles for all project detail pages
├── contact.css             # Styles for contact page only
│
└── assets/
    └── Resume.pdf          # Downloadable resume
    └── my_photo.jpeg  # Profile photo used on home page


##  Pages

| Page | File | Description |
|------|------|-------------|
| Home | `index.html` |  About preview, featured projects |
| About | `about.html` | Bio, skills progress bars, resume |
| Projects | `projects.html` | Grid of all 5 projects  |
| Project Detail | `project1–5.html` | Full feature list and tech stac
##  Pages

| Page | File | Description |
| CSS Animations | Page fade-in on load |
| Media Queries | Mobile responsive layout |


---

## 🚀 How to Run

No installation or setup needed. Just open the files in a browser.

1. Download or clone this repository
2. Open the `portfolio/` folder
3. Double-click `index.html`
4. It opens directly in your browser


---

## CSS Architecture

The CSS is split into **one shared file + one file per page** so each file stays small and easy to understand.

```
common.css          →  Used by ALL pages
                       Contains: reset, body, navbar, buttons,
                       tech-stack tags, footer

index.css           →  Only for index.html
                       Contains: hero, grid cards, section divider

about.css           →  Only for about.html
                       Contains: about layout, skill bars, resume card

projects.css        →  Only for projects.html
                       Contains: page header banner, project grid

project-detail.css  →  Used by project1–5.html
                       Contains: project title, feature grid, buttons

contact.css         →  Only for contact.html
                       Contains: contact grid, form, social links
```

Each HTML file links to **two CSS files**:

```html
<link rel="stylesheet" href="common.css">   
<link rel="stylesheet" href="about.css">    
```

---



##  Projects Showcased

1. **🎵 Melofi** — Spotify-style music streaming app (React, Flask, SQLite, Audius API)
2. **🗺️ Hodora** — City risk mapping platform (React, Leaflet, Flask, SQLite)
3. **🎵 LyricLounge** — Discord music companion bot (Python, discord.py, Deezer API, Last.fm)
4. **🎯 Circle Accuracy Challenge** — Canvas drawing game (HTML5 Canvas, JavaScript, CSS)
5. **⏱ TimeTickQuiz** — CLI trivia quiz app (Python, Threading, Open Trivia DB API)

---

##  Responsive Design

The website is fully responsive. On screens smaller than **768px**:
- The navbar links stack vertically
- Two-column layouts (about, contact, hero) switch to single column
- The profile photo shrinks to fit smaller screens
- Card grids reduce to one column


