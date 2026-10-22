This is a bilingual blog [Legacy Script](https://legacy-script.github.io/) built with [Hugo](https://gohugo.io/) (ananke theme) and [Tina CMS](https://tina.io/), hosted on [GitHub Pages](https://pages.github.com/).

## Setup

- This project assumes that you have Hugo (extended) installed on your local machine. If not, reference [this guide](https://gohugo.io/getting-started/installing/).
- Node.js >= 20 is required for Tina CMS.

## Local Development

Install the project's dependencies (only needed for Tina CMS):

```
npm install
```

Run the project locally:

```
npm run dev
```

This starts Tina CMS along with the Hugo dev server. Open [http://localhost:1313](http://localhost:1313) with your browser to see the result; the Tina visual editor is available at `/admin`.

If you only want to edit Markdown files, plain Hugo is enough:

```
hugo server -D
```

## Writing Posts

Posts live in two content directories (see `config.toml`):

- `content/ru/posts/` — Russian (this is the primary language, served at `/`)
- `content/en/posts/` — English (served at `/en/`)

Create a new Markdown file with frontmatter:

```markdown
---
title: My Post Title
draft: true
---

Text here...
```

Posts with `draft: true` are shown locally with `hugo server -D`, but are skipped during production builds until `draft: false` is set. To keep the language switcher working, use the same filename for both language versions.

## Build Locally

```
npm run build-local
```

You can also build with plain Hugo (Tina is not required for the build):

```
hugo --minify
```

## Deploying the Site

The site is deployed to GitHub Pages automatically: on every push to `main`, the workflow in [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) builds the site with `hugo --minify` and deploys the `public/` output.

## Learn More

To learn more about Tina, take a look at the following resources:

- [Tina Docs](https://tina.io/docs)
- [Getting Started Guide](https://tina.io/guides/tinacms/non-react-based-ssg/guide/)
