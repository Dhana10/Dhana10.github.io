<p align="center"><a href="https://dhana10.github.io/"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/preview-dark.webp"><source media="(prefers-color-scheme: light)" srcset=".github/readme/preview-light.webp"><img src=".github/readme/preview-light.webp" alt="The portfolio at dhana10.github.io on a laptop and a phone. The headline reads: I build AI agents that do real work, safely."></picture></a></p>

<h1 align="center">Dhana Shekhar · Portfolio</h1>

<p align="center">
  The source of <a href="https://dhana10.github.io/"><b>dhana10.github.io</b></a>, the personal site of <b>Dhana Shekhar</b>, an AI Engineer in New York City who builds AI agents, RAG assistants and MCP-connected agents on Azure, AWS and GCP for FinTech and healthcare.
</p>

<p align="center">
  <a href="https://dhana10.github.io/"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/btn-portfolio-dark.svg"><source media="(prefers-color-scheme: light)" srcset=".github/readme/btn-portfolio-light.svg"><img src=".github/readme/btn-portfolio-light.svg" alt="Visit Portfolio"></picture></a>
  <a href="https://dhana10.github.io/resume.pdf"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/readme/btn-resume-dark.svg"><source media="(prefers-color-scheme: light)" srcset=".github/readme/btn-resume-light.svg"><img src=".github/readme/btn-resume-light.svg" alt="Download Resume"></picture></a>
</p>

## What's on the site

| Section | What visitors see |
| --- | --- |
| **Hero** | "I build AI agents that do real work, safely.", a short intro, a résumé download and contact links |
| **About** | What I build (AI platforms, RAG assistants, MCP architecture), quick facts, and a link to the résumé for the full work history |
| **Skills & toolkit** | Twelve groups with 100+ skills and 40 technology logos, from Agentic AI, LLMs & RAG and evals to Azure, AWS, Google Cloud, MLOps, data engineering and AI-assisted development |
| **How I build AI agents** | Five steps: ground, equip, supervise, measure, ship |
| **Selected work** | Statement Pilot, Throughline and the Product & Project Assistants, plus four open-source projects |
| **Education & certifications** | Azure AI Engineer Associate, Oracle Database Programming with SQL, an M.S. in Management, Data Analytics (Indiana Wesleyan University) and a B.Tech in Artificial Intelligence (Vidya Jyoti Institute of Technology) |
| **Contact** | Email, GitHub, résumé, LinkedIn and X |

## How it's built

- **No build step:** all the HTML, CSS and JavaScript live in `index.html`, and the technology logos in `logos.svg`. There is nothing to install.
- **Midnight & Mint design:** a violet main colour, a mint accent for buttons, Space Grotesk for headings and Inter for text.
- **Light and dark mode:** follows the visitor's device setting, and a toggle lets them switch (their choice is remembered).
- **Accessible:** WCAG AA colour contrast in both modes, full keyboard support with a "Skip to content" link, and animations that switch off for visitors who prefer reduced motion.
- **Technology logos:** from [Simple Icons](https://simpleicons.org) (CC0), drawn in one colour so they suit both light and dark mode. Each logo is a trademark of its owner and is shown only to name a tool.
- **Fast:** no frameworks, WebP photos, a small inline SVG icon set and one cached logo file.
- **Ready to share:** a link preview image for LinkedIn and other sites (`og-image.jpg`, 1200 × 627) and structured data that tells search engines who the site is about.
- **Hosted free** on GitHub Pages.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site |
| `resume.pdf` | The résumé behind the "Download Resume" button |
| `logos.svg` | The technology logos used in the Skills and Selected work sections |
| `avatar.jpg`, `avatar.webp`, `avatar-300.webp` | Profile photo, in JPEG and smaller WebP versions |
| `og-image.jpg` | The preview image shown when the link is shared |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | Browser tab and phone home-screen icons |
| `.nojekyll` | Tells GitHub Pages to publish the files exactly as they are |
| `.github/readme/` | The images used in this README |

## Preview it locally

Start a small local server in this folder, so the page loads exactly the way GitHub Pages serves it (opening `index.html` straight from the disk works too, but browsers then block the technology logos):

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Update the content

- **Text:** edit `index.html`. Each section starts with a comment such as `<!-- SKILLS -->`, so it's easy to find.
- **Logos:** each logo is a `<symbol>` in `logos.svg`. A skill shows one with `<svg class="logo" aria-hidden="true"><use href="logos.svg#python"/></svg>Python`.
- **Résumé:** replace `resume.pdf` with the new file, keeping the same name.
- Changes go live a minute or two after they reach the `main` branch.

---

<p align="center"><sub><a href="https://dhana10.github.io/">dhana10.github.io</a> · <a href="https://www.linkedin.com/in/dhana-shekhar">LinkedIn</a> · <a href="https://github.com/Dhana10">GitHub</a><br>Feel free to fork the structure for your own portfolio.</sub></p>
