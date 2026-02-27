# INSTRUCTIONS — Rahul Devikar's Personal Website

> This file is a guide for anyone (including AI assistants) maintaining or adding content to this website.

---

## 📌 Overview

This is a personal website built with **Hugo** and the **PaperMod** theme, deployed to **GitHub Pages** at `https://rahuldevikar.github.io/`.

The site markets Rahul as a **senior software engineer, open source contributor, and PSF member** — not a traditional resume site. The tone is confident, technical, and community-oriented.

---

## 📁 Site Structure

```
my-website/
├── hugo.yaml                  # Main config (title, subtitle, social links, nav menu)
├── content/
│   ├── cv.md                  # Curriculum Vitae (single page)
│   ├── opensource.md          # Open Source contributions (single page)
│   ├── search.md              # Search page (PaperMod built-in)
│   ├── posts/                 # Blog posts
│   │   ├── _index.md          # Blog list page
│   │   └── *.md               # Individual blog posts
│   └── projects/              # Project pages
│       ├── _index.md          # Projects list page
│       └── *.md               # Individual project pages
├── assets/css/extended/
│   └── custom.css             # Custom animations (profile glow, typing subtitle, etc.)
├── layouts/
│   ├── partials/
│   │   ├── extend_head.html   # Google Fonts (JetBrains Mono)
│   │   └── extend_footer.html # Homepage JS animations (typing effect, streak badge, motto)
│   └── shortcodes/
│       └── rawhtml.html       # Shortcode for embedding raw HTML in markdown
├── static/
│   └── Image.jpg              # Profile photo
├── .github/workflows/
│   └── hugo.yaml              # GitHub Actions deployment workflow
└── themes/PaperMod/           # Theme (git submodule — do NOT edit files here)
```

---

## 🔗 Information Sources

When adding or updating content, fetch information from these sources:

| Source | URL | What to fetch |
|--------|-----|--------------|
| **Gist (primary)** | https://gist.github.com/rahuldevikar761/202a18aeac4522e632d7ef08eb1ab399 | Experience, achievements, skills, education, project details |
| **GitHub (personal)** | https://github.com/rahuldevikar | Contribution activity, repos, PRs, open source work |
| **GitHub (corp)** | https://github.com/rahuldevikar761 | Microsoft repos (Agent365), corp contributions |
| **LinkedIn** | https://www.linkedin.com/in/rahul-devikar | Professional summary, endorsements |
| **Agent365 repos** | https://github.com/microsoft/Agent365-Samples | Stars, downloads, SDK details |
| **tox PRs** | https://github.com/tox-dev/tox/pulls?q=author:rahuldevikar761 | PR count, merged contributions |
| **virtualenv PRs** | https://github.com/pypa/virtualenv/pulls?q=author:rahuldevikar761 | PR count, merged contributions |

---

## ✍️ How to Write a Blog Post

### 1. Create the file

Create a new `.md` file in `content/posts/`:

```
content/posts/my-new-post.md
```

Use lowercase kebab-case for the filename (e.g., `service-sdk-vs-library-contributor.md`).

### 2. Front matter template

Every blog post must start with this YAML front matter:

```yaml
---
title: "Your Post Title Here"
date: 2026-02-27
description: "A one-line summary for SEO and link previews"
tags: ["open-source", "python", "microsoft"]
showToc: true
---
```

**Required fields:**
- `title` — Display title (use sentence case)
- `date` — Publication date (YYYY-MM-DD format)
- `description` — Short summary for meta tags and search
- `tags` — Array of lowercase tags for categorization

**Optional fields:**
- `showToc: true` — Show table of contents (recommended for long posts)
- `draft: true` — Mark as draft (visible with `hugo server -D`, hidden in production)
- `weight: 1` — Control sort order (lower = appears first)
- `cover.image` — Path to a cover image
- `cover.alt` — Alt text for cover image

### 3. Content guidelines

- **Add `<!--more-->` after the first paragraph** — This sets the summary/excerpt for list pages and prevents Hugo build errors on long content.
- **Use `##` for main sections** — PaperMod generates the table of contents from `##` and `###` headings.
- **Bold key phrases** — Use `**bold**` for important metrics, project names, and impact statements.
- **Link to real PRs/issues** — Always link to actual GitHub PRs, issues, or repos when referencing contributions.
- **End with a takeaway** — Close with an italicized one-liner or call to action.

### 4. Writing tone

- **First person, confident, technical.** You're a senior engineer sharing real experience.
- **No humble-bragging.** State facts and impact directly.
- **No raw numbers in isolation.** Don't say "700+ contributions" — instead describe what those contributions achieved.
- **No dollar values.** Use percentages for cost/performance improvements (e.g., ">90% cost reduction" not "$2,500 → $270").
- **No contact details in posts.** All contact info lives only on the homepage social icons.

### 5. Example structure

```markdown
---
title: "What I Learned From X"
date: 2026-02-27
description: "Summary here"
tags: ["open-source", "python"]
showToc: true
---

Opening paragraph that hooks the reader and establishes context.

<!--more-->

## Section One

Content with **bold key points** and [links to real things](https://github.com/...).

## Section Two

More content. Use bullet points for lists:
- Point one
- Point two

## Closing Section

Wrap up with insight or advice.

---

*Italicized closing one-liner.* 🚀
```

---

## 🚀 How to Add a Project Page

### 1. Create the file

```
content/projects/my-project.md
```

### 2. Front matter template

```yaml
---
title: "Project Name — Short Description"
date: 2026-02-27
description: "One-line description for SEO"
tags: ["relevant", "tags"]
showToc: true
weight: 1
---
```

Use `weight` to control sort order on the projects list page.

### 3. Recommended sections

- **Overview** — What is the project and your role
- **What I Built** — Technical details, architecture decisions
- **Impact** — Metrics, adoption, stars, downloads (use percentages, not dollar amounts)

---

## 📄 Updating the CV

The CV lives at `content/cv.md`. Keep it **concise and OSS-marketing-focused** — it's not a full resume dump.

### Sections (in order):
1. **Summary** — 2-3 sentences, mention Microsoft + PSF + key impact
2. **Experience** — Grouped by theme (not one section per project). Keep bullet points tight.
3. **Open Source Contributions** — Table format: Project | Role | Impact
4. **Key Impact** — Table of top metrics (always use percentages)
5. **Tech Stack** — Grouped by category, use `·` as separator
6. **Recognition** — PSF, JOSS, press mentions
7. **Education** — Degrees with institution and years

### Rules:
- No dollar values — always show percentages
- No contact details — those are only on the homepage
- Don't copy the full gist — blend and condense

---

## 🎨 Homepage Animations

Custom animations are in two files:

| File | What it controls |
|------|-----------------|
| `assets/css/extended/custom.css` | Profile image glow/pulse/float, typing cursor, streak badge, button hover, motto |
| `layouts/partials/extend_footer.html` | Typing subtitle JS (typewriter effect), streak badge + motto HTML injection |

### Currently active effects:
- ✅ Profile image glow + pulse + float
- ✅ Typing subtitle (typewriter effect with blinking cursor)
- ✅ Streak badge ("🔥 Shipping code every day...")
- ✅ Motto quote with fade-in
- ✅ Button hover lift + shadow

### Previously removed (do NOT re-add):
- ❌ Code rain background
- ❌ Gradient title
- ❌ Stats counter bar
- ❌ Contribution graph

---

## 🛠️ Local Development

```bash
# Start dev server (includes drafts)
hugo server -D --source "c:\Users\radevika\source\repos\personal\my-website"

# Build for production
hugo --source "c:\Users\radevika\source\repos\personal\my-website"
```

If Hugo isn't on PATH in a new terminal:
```powershell
$env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")
```

---

## 🚢 Deployment

Push to the `main` branch of `https://github.com/rahuldevikar/rahuldevikar.github.io`. The GitHub Actions workflow (`.github/workflows/hugo.yaml`) will automatically build and deploy to GitHub Pages.

---

## ⚠️ Common Pitfalls

1. **Never edit files in `themes/PaperMod/`** — Override via `layouts/` or `assets/css/extended/`.
2. **Always add `<!--more-->` in long content pages** — Prevents Hugo `.Summary` slice-bounds errors.
3. **Don't put contact info in content pages** — Email, GitHub, LinkedIn only appear as homepage social icons.
4. **Don't show raw contribution counts** — Describe impact instead of numbers.
5. **Don't use dollar values** — Always convert to percentages.
6. **Use `rawhtml` shortcode for inline HTML** — `{{</* rawhtml */>}} ... {{</* /rawhtml */>}}` (the shortcode is at `layouts/shortcodes/rawhtml.html`).
