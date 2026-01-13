# natehardt.dev

A minimal Hugo blog using Tailwind CSS.

## Colors

- Dark slate: #455a64
- Medium slate: #5f7681  
- Light slate: #7f9aa4

## Local Development

```bash
hugo server -D
```

## Create New Post

```bash
hugo new content/posts/my-post.md
```

## Build for Production

```bash
hugo --minify
```

## Deploy to Cloudflare Pages

1. Push this repo to GitHub
2. Connect to Cloudflare Pages
3. Build command: `hugo --minify`
4. Build output directory: `public`
5. Environment variable: `HUGO_VERSION` = `0.121.0` (or latest)
