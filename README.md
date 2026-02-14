# Tax Business Website

A simple, professional website for a tax preparation business. **English and Spanish** versions with a language selector on first visit.

## Language choice

- **Root** (`index.html`) – First screen: “Welcome / Bienvenido” with **English** and **Español** buttons
- **English** – `en/index.html`, `en/about.html`, `en/contact.html`
- **Spanish** – `es/index.html`, `es/about.html`, `es/contact.html`

Each page in `en/` and `es/` has an **EN | ES** switcher in the nav so visitors can change language anytime.

## Pages (per language)

- **Home** – Landing with hero and service overview
- **About** – About the practice
- **Contact** – Phone, email, address, and contact form

## How to view

Open `index.html` in your browser (double-click the file or drag it into a browser window). Or run a local server from this folder, for example:

```bash
# Python 3
python3 -m http.server 8000

# Then visit http://localhost:8000
```

## Customize

- **Business name:** The site uses **V&G Tax Services**. Search for "V&G Tax Services" in the HTML files to change it.
- **Contact info:** Update the phone, email, and address in `contact.html`.
- **Copy:** Edit the text in each page to match his services and story.

## Contact form

The contact form currently has `action="#"`, so it doesn’t send anywhere. To make it work you can:

- Use a form service (e.g. Formspree, Netlify Forms) and set the form `action` to their URL, or
- Add a small backend (e.g. serverless function or PHP script) that emails the submission.
