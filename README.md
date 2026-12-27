# SEW EASY

A static web guide for sewing machine beginners, built as a front-end web development class project.

## Pages
* `index.html` — Landing page with auto-playing video hero, animated typography, and quick-access navigation.
* `guide.html` — Beginner's guide covering machine types, bobbin standards (Class 15), and maintenance basics.

## Built With
* **Core:** HTML5, CSS3 (5-tier responsive media queries: `<=479px`, `<=739px`, `740px–1049px`, `1050px–1399px`, `>=1400px`)
* **Scripts:** jQuery (`v1.12.4`), Textillate.js (`animate.css`, `jquery.lettering.js`)
* **Icons (CDN):** Bootstrap Icons (`v1.13.2`), Font Awesome (`v6.5.1`)
* **Typography:**
  * Google Fonts (`Playfair Display`, `Playfair Display SC`, `Libre Bodoni`, `Nunito`, `Noto Sans KR`, `Noto Serif KR`)
  * Local Webfonts (`ChosunNm`, `ChosunSg`)

## Folder Structure
```text
├── index.html
├── guide.html
├── css/        # reset, nav, index, guide, footer
├── fonts/      # ChosunNm, ChosunSg (woff/woff2)
├── js/         # jquery-1.12.4.min.js
├── textillate/ # text animation files
└── videos/     # background video assets
