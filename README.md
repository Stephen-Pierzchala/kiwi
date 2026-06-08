# kiwi

A minimalist static blog. Plain HTML and one stylesheet — no frameworks, no build step, no tracking.

## Structure

```
kiwi/
├── index.html          # homepage: the list of posts
├── style.css           # the only stylesheet
└── posts/              # one HTML file per post
    ├── hello-world.html
    └── why-i-built-this.html
```

## Running locally

With auto-reload (requires Node):

```bash
npx live-server
```

Or with Python (no install needed):

```bash
python3 -m http.server
```

Then open the URL it prints (usually http://localhost:8080).

## Adding a post

1. Copy any file in `posts/` and rename it.
2. Edit the title, date, and body.
3. Add a line to the list in `index.html`:

   ```html
   <li>
     <span class="date">YYYY-MM-DD</span>
     <a href="posts/your-post.html">your title</a>
   </li>
   ```

## Deploying

This is fully static, so it works on any static host. For GitHub Pages: push to GitHub, then enable Pages in the repo settings (Settings → Pages → deploy from the `main` branch).
