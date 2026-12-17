# GOK Tree

Source of [goktree.in](https://goktree.in), a small static site published with GitHub Pages.
All pages share one layout (Jekyll layouts only, no theme).

## How it is organised

| Path | What it is |
| --- | --- |
| `_layouts/default.html` | The page shell shared by every page: `<head>`, header, footer |
| `_includes/header.html` | Header and navigation |
| `_data/nav.yml` | Navigation items: add, remove or reorder pages here |
| `_config.yml` | Site title, description, URL and plugins |
| `index.html`, `courses/`, `contact/`, `404.html` | The pages: a few lines of front matter plus their content |
| `css/` | `reset.css` (generic reset) and `main.css` (site styles) |
| `img/` | `logo.png` is the full-size master; the favicon, apple-touch icon and share image are derived from it |

## Add a page

1. Create `<name>/index.html` containing:

   ```html
   ---
   layout: default
   title: Page title
   ---
   <h1>Page title</h1>
   ```

2. Add it to `_data/nav.yml`.

## Preview locally

GitHub builds the site on every push, so you can simply push and check goktree.in.
To preview on your own computer you need Ruby:

```bash
bundle install
bundle exec jekyll serve    # then open http://localhost:4000
```

Opening the `.html` files straight from disk no longer works, because the pages rely on the layout.

## Things to fill in

- `description` in `_config.yml` (used by search results and link previews)
- Content for Home, Courses and Contact (marked `TODO` in each file)

## Notes

- Links and asset paths start with `/` (for example `/css/main.css`) so that `404.html` renders correctly at any URL depth.
- The year in the footer is generated when the site is built.
