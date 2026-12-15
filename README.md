# Quantum Developments Robotics Portfolio

Welcome to my personal portfolio! This website showcases my robotics projects, engineering designs, and how I use AI tools to build them. It highlights my technical expertise, creativity, and passion for innovation.

## About This Repository

This repository contains the source code for my GitHub Pages portfolio. The portfolio is designed to provide an overview of my skills, experiences, and projects in a visually appealing and professional format.

- **Live Portfolio**: [JoeMagEng.github.io](https://JoeMagEng.github.io)

---

## Features

- **Responsive Design**: Ensures the website is user-friendly on desktops, tablets, and mobile devices.
- **Skills Section**: Highlights key technical skills relevant to robotics and engineering.
- **Professional Contact Information**: Provides an easy way to connect via email or view my GitHub profile.
- **Projects**: A card for each project on the homepage, linking to its own page.

---

## Adding a New Project

Project pages are Markdown files. GitHub Pages (Jekyll) turns each one into a page and adds its card to the homepage automatically.

1. Copy `PROJECT_TEMPLATE.md` to `_projects/<short-name>.md` (for example `_projects/robot-arm.md`).
2. Fill in the top section (title, summary, date, tags) and the Problem, Build, Results and Next time sections.
3. Optional: add a simple line drawing at `_includes/figs/<short-name>.svg` and set `figure: <short-name>`. It shows on the card until there is a cover photo.
4. Put photos in `assets/projects/<short-name>/`. Resize them to about 1600px wide so pages load fast. Set `cover:` to the best one.
5. If the project has code, link its repo with `repo:` and use the same headings in that repo's README.
6. Commit and push. The site rebuilds in a minute or two.

Tip: take phone photos and jot notes while you build, then write the page at each milestone.

To preview locally (optional): `gem install jekyll -v 3.10.0 webrick` then `jekyll serve` and open http://localhost:4000/.

---

## Technologies Used

- **HTML**: For structuring the content.
- **CSS**: For styling and ensuring a professional design.
- **Jekyll**: Built into GitHub Pages; turns the Markdown project files into pages.
- **GitHub Pages**: For hosting and deployment.

---

## How to Contribute

I welcome feedback and suggestions to improve this portfolio! Feel free to:
1. Clone the repository:
   ```bash
   git clone https://github.com/JoeMagEng/JoeMagEng.github.io.git
