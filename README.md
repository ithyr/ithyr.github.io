# Ingrid Thyr — personal research website

This is a small, static website built with HTML and CSS. It is designed for GitHub Pages and does not require a build step or a paid hosting plan.

## Files

- `index.html` — page content
- `style.css` — colors, typography, spacing, and responsive layout
- `documents/` — place your CV PDF here, named `cv.pdf`
- `images/` — optional images

## Before publishing

1. In `index.html`, replace `YOUR_EMAIL@example.com` with your preferred public email address.
2. Add your current institutional affiliation.
3. Review the biography and research descriptions; edit or remove anything that is not current.
4. Put your CV PDF in `documents/` and name it `cv.pdf`.
5. Add publication entries by copying the commented example in the Publications section and removing the HTML comment markers.

## Publish with GitHub Pages

1. Sign in to GitHub.
2. Create a **new public repository** named exactly `YOUR-GITHUB-USERNAME.github.io`.
3. Upload the contents of this folder (the files inside it, not the enclosing folder) to the repository's root.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Choose branch `main` and folder `/ (root)`, then save.
7. Wait a few minutes and visit `https://YOUR-GITHUB-USERNAME.github.io`.

## Updating the site

Edit `index.html` to change text, add projects, or add publications. Edit `style.css` to change the design. Commit your changes to the `main` branch; GitHub Pages will publish them automatically.

## A few useful HTML patterns

A link to a paper:
```html
<a href="https://example.com/paper.pdf">PDF</a>
```

A publication entry:
```html
<article class="paper">
  <p class="paper-title">Title of article</p>
  <p>Coauthor names. <em>Journal Name</em>, year.</p>
  <p class="paper-links"><a href="https://example.com/paper.pdf">Paper</a></p>
</article>
```
