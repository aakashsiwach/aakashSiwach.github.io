# Aakash Siwach — Portfolio

Personal portfolio for **Aakash Siwach** — Software Development Engineer (SDE II) & Former Project Lead, built with **vanilla HTML, CSS & JavaScript** (no build step) and deployed on **GitHub Pages** at <https://aakashsiwach.github.io/>.

## Features

- **Executive Theme** — obsidian slate dark theme & clean light theme toggle, architectural grid backdrop, and responsive mobile navigation.
- **Unified Projects & Repositories** — filterable showcase covering open-source GitHub repositories (`CodeAtlas`, `Cerepath`, `CEREPATH Guardian`, `Artificial Human`, `JobPilot MCP`, `ScaleTest MCP`, `AI Document Analyzer`, `TaintMap`, `MergeWorthy`, `Interviews Learning`, `Test Case Management`, `Shubh Nimantran`, etc.) alongside production enterprise work (`QA Scanner`, `Bancstac`, `Tendable`).
- **Resume & Profiles** — single up-to-date resume PDF ([Aakash_Siwach_Resume.pdf](assets/Aakash_Siwach_Resume.pdf)), `mailto:` contact form, plus GitHub, LinkedIn, and HackerRank profile links.
- **Interactive Lab & Interview Prep** — three vanilla JS mini-apps (Bug Squasher, Code Typing Speed Test, Stack Memory Match), hidden CLI terminal (`~`, type `help`), Konami code confetti, and the standalone [Interview Prep Hub](interview/).

## Structure

```
.
├── index.html                      # main single-page portfolio
├── 404.html                        # custom not-found page
├── robots.txt                      # crawler rules
├── sitemap.xml                     # search-engine sitemap
├── site.webmanifest                # PWA metadata
├── .nojekyll                       # serve assets untouched on Pages
├── interview/                      # standalone interview study plan app
└── assets/
    ├── Aakash_Siwach_Resume.pdf    # latest 1-page SDE II resume
    ├── css/style.css               # theme tokens & responsive styles
    ├── js/main.js                  # animations, filters, theme, terminal
    ├── js/games.js                 # interactive lab mini-games
    ├── img/og-cover.jpg            # social share image (1200x630)
    └── img/profile.jpg             # portrait photo
```

## Local Preview

```bash
python -m http.server 8080   # visit http://localhost:8080
```
