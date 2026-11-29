# davdleet.com

Static portfolio site. Three files, no build step.

- `index.html` — home page: projects, work, contact
- `cv.html` — CV page with a "Print or save as PDF" button
- `style.css` — shared styles

## Preview

Open `index.html` in a browser. The nav links that start with `/` (the name, Projects, Work)
only resolve once the site is served from a domain root; to test them locally run:

```
python -m http.server 8000
```

and open http://localhost:8000.

## Hosting on davdleet.com

Any static host works. Two common routes:

**GitHub Pages**
1. Push this folder to a public repository (for example `davdleet/davdleet.github.io`).
2. Repository Settings → Pages → deploy from the `main` branch.
3. Set the custom domain to `davdleet.com` in the same screen, then at your domain registrar
   add the DNS records GitHub shows you.

**Cloudflare Pages or Netlify**
1. Create a project and upload this folder (or connect the repository).
2. Add `davdleet.com` as a custom domain and follow the DNS instructions.

## Editing

- Project write-ups are `<article class="project">` blocks in `index.html`.
- When a repository becomes public, change its `Source` line from "Private" to a link.
- Keep `cv.html` in step with the CV document when it changes.
- Before making any repository public, check that no `.env` or key files are committed.
