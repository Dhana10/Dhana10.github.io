<p align="center"><a href="https://dhana10.github.io/"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/preview-dark.webp"><source media="(prefers-color-scheme: light)" srcset=".github/readme/preview-light.webp"><img src=".github/readme/preview-light.webp" alt="The portfolio at dhana10.github.io on a laptop and a phone. The headline reads: I build AI agents that do real work, safely."></picture></a></p>

<h1 align="center">Dhana Shekhar · Portfolio</h1>

<p align="center">
  The source of <a href="https://dhana10.github.io/"><b>dhana10.github.io</b></a>, the personal site of <b>Dhana Shekhar</b>, a Senior AI Engineer in New York City who builds AI agents, RAG assistants and MCP-connected agents on Azure, AWS and GCP for FinTech and healthcare.
</p>

<p align="center">
  <a href="https://dhana10.github.io/"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/btn-portfolio-dark.svg"><source media="(prefers-color-scheme: light)" srcset=".github/readme/btn-portfolio-light.svg"><img src=".github/readme/btn-portfolio-light.svg" alt="Visit Portfolio"></picture></a>
  <a href="https://dhana10.github.io/resume.pdf"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/btn-resume-dark.svg"><source media="(prefers-color-scheme: light)" srcset=".github/readme/btn-resume-light.svg"><img src=".github/readme/btn-resume-light.svg" alt="Download Resume"></picture></a>
</p>

## What's on the site

| Section | What visitors see |
| --- | --- |
| **Hero** | "I build AI agents that do real work, safely.", a short intro, a résumé download and contact links |
| **About** | Current work at National Datacare, earlier roles at Capital One and Cigna, and quick facts |
| **Skills & toolkit** | Nine groups, from Agentic AI and LLMs & RAG to cloud, MLOps, data engineering and dev tools |
| **Experience** | Senior AI Engineer at National Datacare (Mar 2026 – Present), AI Engineer at Capital One (Jun 2024 – Mar 2026) and Machine Learning Engineer at Cigna (Jan 2022 – Dec 2023), plus "How I build AI agents" in five steps |
| **Selected work** | Statement Pilot, Throughline and the Product & Project Assistants, plus four open-source projects |
| **Education & certifications** | Azure AI Engineer Associate, Oracle Database Programming with SQL, an M.S. in Management, Data Analytics (Indiana Wesleyan University) and a B.Tech in Artificial Intelligence (Vidya Jyoti Institute of Technology) |
| **Contact** | Email, GitHub, résumé, LinkedIn and X |

## How it's built

- **One file, no build step:** all the HTML, CSS and JavaScript live in `index.html`. There is nothing to install.
- **Midnight & Mint design:** a violet main colour, a mint accent for buttons, Space Grotesk for headings and Inter for text.
- **Light and dark mode:** follows the visitor's device setting, and a toggle lets them switch (their choice is remembered).
- **Accessible:** WCAG AA colour contrast in both modes, full keyboard support with a "Skip to content" link, and animations that switch off for visitors who prefer reduced motion.
- **Fast:** no frameworks, WebP photos and a small inline SVG icon set.
- **Ready to share:** a link preview image for LinkedIn and other sites (`og-image.jpg`, 1200 × 627) and structured data that tells search engines who the site is about.
- **Hosted free** on GitHub Pages.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site |
| `resume.pdf` | The résumé behind the "Download Resume" button |
| `avatar.jpg`, `avatar.webp`, `avatar-300.webp` | Profile photo, in JPEG and smaller WebP versions |
| `og-image.jpg` | The preview image shown when the link is shared |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | Browser tab and phone home-screen icons |
| `.nojekyll` | Tells GitHub Pages to publish the files exactly as they are |
| `.github/readme/` | The images used in this README |

## Preview it locally

Open `index.html` in a browser. To see it exactly the way GitHub Pages serves it, start a small local server in this folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Update the content

- **Text:** edit `index.html`. Each section starts with a comment such as `<!-- EXPERIENCE -->`, so it's easy to find.
- **Résumé:** replace `resume.pdf` with the new file, keeping the same name.
- Changes go live a minute or two after they reach the `main` branch.

---

<p align="center"><sub><a href="https://dhana10.github.io/">dhana10.github.io</a> · <a href="https://www.linkedin.com/in/dhana-shekhar">LinkedIn</a> · <a href="https://github.com/Dhana10">GitHub</a><br>Feel free to fork the structure for your own portfolio.</sub></p>
