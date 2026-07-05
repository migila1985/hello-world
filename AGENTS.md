# AGENTS.md

## Cursor Cloud specific instructions

This repository is a single static HTML page (`index.html`) — a Dutch-language
marketing/landing page for the fictional "Vertex IT" consultancy. There is **no
package manager, no build step, and no backend**.

- Tailwind CSS and Google Fonts are loaded from CDNs at runtime. Correct styling
  therefore requires internet access; without it the page still works but renders
  unstyled.
- The contact form is handled entirely client-side (inline `<script>` at the
  bottom of `index.html`): it validates required fields and shows a success/error
  message. It does not POST anywhere, so there is nothing server-side to run.

### Running

Serve the repo root as a static site and open the page in a browser:

```
python3 -m http.server 8000   # then visit http://localhost:8000/
```

There is no lint, test, or build tooling configured in this repo.
