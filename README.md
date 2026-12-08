<div align="center">

<h1>Jonathan Choe: Portfolio</h1>

<p><b>A one-page personal site: who I am, what I've built, how to reach me. Plain HTML and CSS, no build step.</b></p>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/status-first%20hand--written%20site%20(Feb%202026)-6c757d)

[Run it](#run-it) · [Sections](#sections) · [Make it yours](#make-it-yours) · [Timeline](#timeline)

<img src="docs/screenshot-desktop.png" alt="Portfolio hero: Cybersecurity Analyst and Web Developer" width="720">

</div>

## Run it

```bash
git clone https://github.com/Somewhatmilk/Portfolio-.git
cd Portfolio-
start index.html            # macOS: open index.html · Linux: xdg-open index.html
```

To publish it: repo **Settings → Pages → Deploy from branch → main / root**.

## Sections

- **Hero:** name, role line, links to the featured project and GitHub
- **About:** short background
- **Experience, awards, certifications:** bento-style cards
- **Featured projects** (JenuFit Assistant Chatbot, SCL-Toolkit, SproutScan) and **contact** links
- **Responsive:** one column on phones

<img src="docs/screenshot-mobile.png" alt="Mobile layout" width="220">

## Make it yours

Everything lives in two files: edit the text in `index.html`, colours and spacing in `style.css` (CSS variables at the top). Swap `assets/me.jpeg` for your photo.

## Project structure

```
index.html     page content and structure
style.css      layout (bento cards), colours, responsive rules
assets/        profile photo
docs/          README screenshots
```

Fonts (Inter) and icons (Font Awesome 6) load from their CDNs.

## Timeline

| When | Stage |
|---|---|
| 12–18 Feb 2026 | Built in one week as my first hand-written portfolio page. |
| Nov 2026 | Tidy-up: local editor config removed, `.gitignore`, © encoding fixed, `rel="noopener noreferrer"` on external links, photo moved to `assets/`, README with screenshots. |