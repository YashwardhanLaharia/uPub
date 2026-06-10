# µPub

> A zero-build, single-file browser runtime for viewing Markdown files as a website.

No build step. No templates. No database. Place the `index.html` and `config.json` files in any directory containing `.md` files, run a static file server, and open your browser.

## For Whom?

µPub is built for developers, technical writers, digital gardeners, and students who want a visually polished frontend for raw text files without the burden of modern web development. It treats Markdown as the absolute source of truth, keeping your files completely untouched by any build steps or framework garbage. Architecturally, it's stripped down to the absolute essentials — just a single `index.html` engine and a `config.json` file — making it a lightweight alternative for anyone who finds mainstream tools overkill.

### Use this IF

- **You hate framework bloat:** You want to view your Markdown files exactly how they are. No front matter, layout files, theme folders, or `npm install` just to read text in a browser.
- **You're a digital gardener:** You maintain a personal wiki of interconnected `.md` files in Obsidian, VS Code, or plain text, and want to browse them as a styled site without leaving your editor workflow.
- **You're managing local docs:** You need a quick, frictionless way to click through a self-hosted wiki, infrastructure notes, a homelab setup, or a personal knowledge base.
- **You author in Markdown, distribute as PDF:** You rely on the browser's native **Print to PDF** for final handouts, manuals, or digital distribution, and you want CSS paged-media control (page breaks, margins, headers, page numbers) without a heavy PDF toolchain. Students who write in Markdown and submit assignments as PDFs.
- **You prototype and share:** You need to point someone at `python -m http.server` and have them browsing your Markdown files in 10 seconds with zero explanation.

### Do NOT use this if

> **The rule of thumb:** If what you're trying to do isn't explicitly listed above, this project isn't for you.

The second you start reaching for SEO optimization, search bars, tag sorting, analytics, RSS feeds, comments, user authentication, or a database — stop. Move your Markdown files to a real SSG (Hugo, Jekyll, Astro) or a web framework. µPub physically cannot do any of this by design.

## What µPub IS

- A client-side Markdown rendering engine (~100 lines of JS, single `index.html`)
- A frictionless local previewer for people who write Markdown and want to see it styled as a cohesive site
- A hash-router that lets you navigate between `.md` files via `[link](file.md)` without 404s
- A theme loader — swap the look via one line in `config.json` (pulls from simov/markdown-themes via CDN)

## What µPub is NOT

- **Not an SSG** — no Hugo, Jekyll, Eleventy. Zero compilation. Zero terminal commands beyond a static file server.
- **Not for production** — no SEO, no server-side rendering, no crawler-friendly output. Your content lives in raw `.md` files served over HTTP.
- **Not extensible** — no plugin system, no shortcodes, no front matter, no templating language. The moment you need these, reach for a real SSG.
- **Not a CMS** — no WYSIWYG, no admin panel, no database. You edit files in your text editor.

## Quick Start

1. Drop `index.html` and `config.json` into any directory of `.md` files.
2. Serve: `python -m http.server` (or frankly any static file server of your choice)
3. Open `http://localhost:8000`

That's it. Edit a `.md` file, refresh the browser, see the change.

## Configuration

`config.json` supports:

| Key | Description | Default |
| - | - | - |
| `theme` | CSS theme from [simov/markdown-themes](https://github.com/simov/markdown-themes) | `github` |
| `width` | Max-width of content container | `800px` |
| `hljs_theme` | Code syntax highlighting theme from [highlight.js](https://highlightjs.org) | `github` |
| `compiler_options` | Options passed to `marked.parse()` | `{}` |
| `print.page_numbers` | Show page numbers when printing / saving as PDF | `false` |
| `print.page_number_position` | Position of page number: `bottom-right`, `bottom-center`, `bottom-left`, `top-right`, `top-center`, `top-left` | `bottom-right` |
| `print.page_number_format` | Format string for page number. Use `{page-number}` and `{total-pages}` as placeholders | `{page-number}` |
| `print.margin` | Object: `{ top, right, bottom, left }` — page margins for print and on-screen padding when page borders are enabled. Non-zero margins required to reserve space for page numbers (defaults to `0` when not set). | (not set) |
| `print.page_borders` | Object: `{ enabled, width, color, style }` — draw a repeating border on each printed page. Uses `position: fixed` which repeats on every page in both Chromium and Firefox. | (not set) |

> **Note:** Page numbering uses CSS Paged Media (`@page` margin boxes), which is supported in Chromium-based browsers (Chrome, Edge) but not in Firefox. Firefox users can use the built-in "Headers & footers" option in the print dialog instead.
>
> **Note:** Page borders use `position: fixed` which repeats on each printed page. This works in both Chromium and Firefox, unlike page numbering.

### Available markdown themes

`foghorn`, `ghostwriter`, `github`, `github-dark`, `godspeed`, `markdown`, `markdown-alt`, `markdown5`–`markdown9`, `markedapp-byword`, `new-modern`, `radar`, `screen`, `solarized-dark`, `solarized-light`, `torpedo`, `vostok`

### Available code highlight themes

`atom-one-dark`, `atom-one-light`, `github`, `github-dark`, `github-dark-dimmed`, `monokai`, `monokai-sublime`, `night-owl`, `nord`, `stackoverflow-dark`, `stackoverflow-light`, `tokyo-night-dark`, `vs`, `vs2015`, `xcode`

A full list of available highlight.js themes can be found at [https://github.com/highlightjs/highlight.js/tree/main/src/styles](https://github.com/highlightjs/highlight.js/tree/main/src/styles).
