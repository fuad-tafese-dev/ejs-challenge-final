# EJS Blog Challenge

This is a small blog website I built with Node.js, Express, and EJS templates while learning server-side rendering. The home page lists blog posts, and I can write a new post from the compose page.

Each post gets its own page, and the URL is matched from the post title using lodash, so titles with different capitalization still work. There are also About and Contact pages, with shared header and footer templates.

One honest note: posts are stored in an in-memory array, so they disappear when the server restarts. Adding a database was the next step in my learning, which I did in a later version of this blog.

## How to run it

You need Node.js:

```
npm install
node app.js
```

Then open http://localhost:3000 in your browser.

Fuad Tafese — github.com/fuad-tafese-dev
