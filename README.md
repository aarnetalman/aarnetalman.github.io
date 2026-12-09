# talman.fi

Source for [talman.fi](https://talman.fi), built with [MonoBlogger](https://github.com/aarnetalman/monoblogger).

- `posts/` blog posts (a folder with `index.md` and its images, or a single `.md` file)
- `pages/` pages such as About, Research and Publications; `pages/home` is the intro on the front page
- `static/` files copied as-is to the site root (CV)
- `config.json` site details, navigation and theme

```bash
npm install
npm run build   # writes the site to public/
npm run dev     # build and preview at http://localhost:3000
```

Pushing to `main` builds and deploys the site with GitHub Actions.
