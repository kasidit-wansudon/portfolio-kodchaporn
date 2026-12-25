# portfolio-kodchaporn

Portfolio site of Kodchaporn, a UX/UI designer. One static page in plain HTML, CSS and JavaScript, with no build step.

**Live:** https://kasidit-wansudon.github.io/portfolio-kodchaporn/ (GitHub Pages)

## Run

```bash
python3 -m http.server 8917   # http://localhost:8917
```

## Deploy

Every push to `main` publishes the site.

## Good to know

- The contact form sends nothing by itself. It opens the visitor's mail program with the message filled in, addressed to the email in `handleSubmit`.
- Styles and scripts are inside `index.html`. `css/style.css` and `js/main.js` belong to the earlier version, `old_index.html`; editing them does not change the live page.
- Keep asset paths relative (`assets/...`). The live site sits in a subfolder, so a path that starts with `/` works in the local preview but breaks online.
- Each project's slide count is written twice in `index.html`: in `sliderGroups` and in the counter text (for example "1 / 8"). Change both when you add or remove a slide.
