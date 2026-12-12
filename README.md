# portfolio
This my demo of portfolio project!
# Portfolio Project — Atakan Özden

A personal portfolio website built with Python and Flask to showcase my background, programming skills, and example projects. Visitors can explore projects by category and leave a message through the feedback form.

## Features

- **About Me:** Information about my interests, education, and goals.
- **Skills:** Categories for Python, Discord bots, HTML, and database projects.
- **Dynamic Project Display:** View a project image by clicking the corresponding “SHOW PROJECT” button.
- **GitHub Links:** Explore projects with configured repository links.
- **Feedback Form:** Save visitors’ email addresses and messages to a local `form.txt` file.
- **Custom Design:** A purple color palette, hover effects, and smooth scrolling.

## Technologies Used

| Technology | Purpose |
| --- | --- |
| Python | Server-side logic |
| Flask | Routing, request handling, and form processing |
| Jinja2 | Conditional project rendering |
| HTML5 | Page structure and forms |
| CSS3 | Styling, layout, and visual effects |

## Usage

1. Use the navigation menu to visit **HOME**, **ABOUT**, or **MY SKILLS**.
2. Click **SHOW PROJECT** under a skill category to display its project image.
3. If a GitHub URL has been configured, click **GitHub'da aç** (“Open on GitHub”) to visit it.
4. Enter your email address and message in the **FEEDBACK** section, then click **SEND**.

Feedback is appended to `form.txt` in the project directory. The form stores messages locally; it does not send emails.

## Project Structure

```text
Portfolio project/
├── main.py                 # Flask application and form processing
├── form.txt                # Saved feedback
├── templates/
│   └── index.html          # Main page and Jinja2 template
└── static/
    ├── css/
    │   └── style.css       # Website styles
    └── img/                # Profile, skill, and project images
```

## Customization

- Edit `templates/index.html` to update personal information and skill descriptions.
- Replace the images in `static/img/` with your own.
- Modify `static/css/style.css` to adjust colors, fonts, and layout.
- Add your repository URLs to the empty GitHub links in the Python and Discord categories.

> `form.txt` may contain visitors’ email addresses and messages. Keep real feedback out of the public repository.

## Developer

**Atakan Özden**

[GitHub — @Atak-O](https://github.com/Atak-O)
