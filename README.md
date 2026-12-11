# Mayookha K. | Personal Portfolio

A responsive personal portfolio website for **Mayookha K.**, a third-year B.Tech (Computer Science and Engineering, Data Science) student at St. Thomas College of Engineering and Technology, Kannur, Kerala.

Built with plain **HTML, CSS and JavaScript**. No frameworks, no Node.js, no build step.

## Sections

- **Home**: introduction, tagline, resume download and LinkedIn link
- **About**: short introduction and quick facts
- **Skills**: programming and data science, tools and technologies, AI tools
- **Projects**: Healthcare Big Data Analysis, SQL Migrator (group project), NASA Ghost Explorer
- **Leadership**: ISTE Executive Committee (completed), Nature Club Executive Committee (current)
- **Internships**: Dinesh IT Systems (DITS), Kannur, and Neovent Innovations
- **Education**: B.Tech and Higher Secondary
- **Soft skills** and **Contact**

## Design features

- Soft glass-style cards in a navy, lavender and white palette
- Slowly flowing silk-wave background that leans gently toward the cursor
- Light 3D tilt on cards (desktop only)
- Responsive layout with a mobile menu and smooth scrolling
- Respects the "reduce motion" accessibility setting

## Project structure

```
index.html   page content
style.css    all styling
main.js      animations, interactions and embedded images
```

`main.js` also stores the profile photo, project screenshots and resume as embedded data at the bottom of the file, so only these three files are needed. Do not edit that block.

## Run locally

1. Put the three files in one folder.
2. Open the folder in VS Code.
3. In the terminal, run:

```
python -m http.server 8000
```

4. Open `http://localhost:8000` in your browser.

Opening `index.html` directly in a browser also works.

## Publish on GitHub Pages

1. Upload `index.html`, `style.css`, `main.js` and `README.md` to the top level of a repository.
2. Go to **Settings > Pages**.
3. Under **Branch**, choose `main` and `/ (root)`, then save.
4. The site appears at `https://mayookha-k.github.io/<repository-name>/` after a minute or two.

## Customising

- Text and links: `index.html`
- Colours: the variables at the top of `style.css` (`--navy`, `--lav`, `--purple`)
- Wave speed and colours: the `layers` list at the top of `main.js`

## Projects shown

| Project | Technologies |
| --- | --- |
| Healthcare Big Data Analysis | Python, Hadoop, PySpark, Data Processing |
| SQL Migrator (group project) | Python, MySQL, PostgreSQL, HTML, CSS |
| NASA Ghost Explorer | Python, HTML, CSS, JavaScript, NASA/PDS datasets |

## Contact

- Email: pmayookha@gmail.com
- LinkedIn: https://www.linkedin.com/in/mayookha-k-a0265532a
- GitHub: https://github.com/Mayookha-k
