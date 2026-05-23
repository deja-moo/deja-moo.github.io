# deja-moo.github.io

Personal portfolio site — macOS Finder aesthetic, pure static HTML/CSS/JS, hosted on GitHub Pages.

## Deploy

```bash
git init
git add .
git commit -m "Initial portfolio"
git remote add origin https://github.com/deja-moo/deja-moo.github.io.git
git push -u origin main
```

Then go to **GitHub → repo Settings → Pages → Source: Deploy from branch → `main` / `/ (root)`**.

Live at: **https://deja-moo.github.io**

## Customise

Search the file for `TODO` — every placeholder is marked. Key ones:

| TODO | What to do |
|---|---|
| Headshot | Add `static/images/headshot.png`, swap the placeholder div for an `<img>` tag |
| LinkedIn / email | Replace `#` hrefs in header and footer |
| Projects | Edit each `list-row` block — name, desc, stack, status, emoji/image |
| Writing | Edit each `writing-row` block |
| Experiments | Edit each `writing-row` in the experiments view |
| Bio | Update the info panel paragraph |
| Skills | Update the three `info-group` blocks |
| GA tag | Uncomment and fill in your Google Analytics ID, or delete |
| OG tags | Uncomment and fill in for link previews |

## File structure

```
/
├── index.html          ← entire site
└── static/
    └── images/
        ├── headshot.png       ← your photo (42×42 display, higher-res ok)
        └── *.png              ← project thumbnails (28×28 display)
```

## Project row filtering

Each `<a class="list-row">` has a `data-cat` attribute with space-separated tags:

```html
<a href="..." class="list-row" data-cat="ai web">
```

These tags must match the `data-filter` values on sidebar buttons. Current tags: `ai`, `web`, `cv`.
Add or rename freely — just keep sidebar buttons and `data-cat` values in sync.
