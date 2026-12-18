# Psychotherapy Pulse website

## How to run

```bash
npm install -g http-server && http-server
```

## Structure

- `index.html`: homepage: sign-up form, latest issue preview, about, FAQ, author, contact.
- `past-newsletters.html`: archive of every issue, each linking to its own summary page.
- `issues/YYYY-MM.html`: one summary page per monthly issue.
- `styles.css`: shared styles for every page, including dark mode.
- `sitemap.xml`: update this whenever a page is added.

## Adding a new issue

1. Copy the newest file in `issues/` and rename it to the new year and month, for example `issues/2026-11.html`.
2. Update the title, date, description, canonical URL, structured data and topic list.
3. Add a card at the top of `past-newsletters.html` and link it to the new page.
4. Update the "Latest issue" section on `index.html`.
5. Add the new URL to `sitemap.xml` and bump the archive's last-modified date.

The sign-up form is an EmailOctopus embed that posts to EmailOctopus, and the contact form opens the visitor's email app. No build step or server is required.
