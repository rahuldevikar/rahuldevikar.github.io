# My Personal Website

A personal website built with [Hugo](https://gohugo.io/) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod/) theme.

## Local Development

```bash
# Start the development server
hugo server -D

# Build for production
hugo --minify
```

## Deploy to GitHub Pages

1. Create a GitHub repository named `yourusername.github.io`
2. Push this code to the `main` branch
3. Go to **Settings → Pages → Source** → select **GitHub Actions**
4. The site will auto-deploy on every push to `main`

## Customize

- Edit `hugo.yaml` to update your name, bio, social links, and site settings
- Add a profile picture as `static/profile.jpg`
- Add blog posts in `content/posts/`
- Add projects in `content/projects/`
- Edit your CV at `content/cv.md`
