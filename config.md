# Configuration

`config.json` is optional — every key falls back to a built-in default if missing or invalid. Place it alongside `index.html` in your project root.

## Quick Reference

| Key | Type | Default |
| - | - | - |
| `theme` | `string` | `"github"` |
| `width` | `string` | `"800px"` |
| `hljs_theme` | `string` | `"github"` |
| `compiler_options` | `object` | `{}` |
| `print.page_numbers` | `boolean` | `false` |
| `print.page_number_position` | `string` | `"bottom-right"` |
| `print.page_number_format` | `string` | `"{page-number}"` |
| `print.margin` | `object` | not set |
| `print.page_borders` | `object` | not set |

## Display & Theming

### `theme`

Controls the overall Markdown body styling pulled from [simov/markdown-themes](https://github.com/simov/markdown-themes).

| | |
| - | - |
| **Type** | `string` |
| **Default** | `"github"` |
| **Example** | `"solarized-light"` |

`foghorn`, `ghostwriter`, `github`, `github-dark`, `godspeed`, `markdown`, `markdown-alt`, `markdown5`, `markdown6`, `markdown7`, `markdown8`, `markdown9`, `markedapp-byword`, `new-modern`, `radar`, `screen`, `solarized-dark`, `solarized-light`, `torpedo`, `vostok`

### `width`

Sets the max-width of the content container via the `--upub-width` CSS variable.

| | |
| - | - |
| **Type** | `string` |
| **Default** | `"800px"` |
| **Example** | `"100%"`, `"960px"`, `"60rem"` |

Any valid CSS max-width value is accepted.

### `hljs_theme`

Controls syntax highlighting for code blocks via [highlight.js](https://highlightjs.org).

| | |
| - | - |
| **Type** | `string` |
| **Default** | `"github"` |
| **Example** | `"monokai"` |

The value is sanitized to alphanumeric, underscore, and hyphen characters only.

`atom-one-dark`, `atom-one-light`, `github`, `github-dark`, `github-dark-dimmed`, `monokai`, `monokai-sublime`, `night-owl`, `nord`, `stackoverflow-dark`, `stackoverflow-light`, `tokyo-night-dark`, `vs`, `vs2015`, `xcode`

A full list is available at [highlight.js styles](https://github.com/highlightjs/highlight.js/tree/main/src/styles).

## Markdown Compilation

### `compiler_options`

Passed directly to `marked.parse()`. Use this to configure Markdown parsing behavior.

| | |
| - | - |
| **Type** | `object` |
| **Default** | `{}` |
| **Example** | `{ "gfm": true, "breaks": false }` |

See the [marked documentation](https://marked.js.org/using_advanced#options) for all supported options.

## Print / PDF Output

These keys only take effect when the user prints or saves to PDF. Options are grouped under a `print` object in `config.json`.

### `print.page_numbers`

Show page numbers when printing.

| | |
| - | - |
| **Type** | `boolean` |
| **Default** | `false` |
| **Example** | `true` |

Uses CSS Paged Media (`@page` margin boxes), supported in Chromium-based browsers (Chrome, Edge) but **not** in Firefox. Firefox users can use the built-in "Headers & footers" option in the print dialog as a workaround.

### `print.page_number_position`

Position of the page number on the printed page.

| | |
| - | - |
| **Type** | `string` |
| **Default** | `"bottom-right"` |
| **Example** | `"bottom-center"` |

Accepted values:

`bottom-right`, `bottom-center`, `bottom-left`, `top-right`, `top-center`, `top-left`

### `print.page_number_format`

Format string for page numbers. Use tokens as placeholders.

| | |
| - | - |
| **Type** | `string` |
| **Default** | `"{page-number}"` |
| **Example** | `"Page {page-number} of {total-pages}"` |

Available tokens:

| Token | Renders to |
| - | - |
| `{page-number}` | The current page number |
| `{total-pages}` | The total number of pages |

### `print.margin`

Page margins for print output. When `print.page_borders` is enabled, these margins also apply as on-screen padding.

| | |
| - | - |
| **Type** | `object { top, right, bottom, left }` |
| **Default** | not set (each side defaults to `"0"`) |
| **Example** | `{ "top": "24pt", "right": "24pt", "bottom": "24pt", "left": "24pt" }` |

Each value is a CSS length string (`pt`, `mm`, `in`, `px`, etc.).

Previously `margin` accepted a single string value. For backward compatibility, a legacy string is automatically converted to an object where the value is applied only to the edge matching `print.page_number_position`. For example, `"24pt"` with position `"bottom-center"` becomes `{ top: "0", right: "0", bottom: "24pt", left: "0" }`.

### `print.page_borders`

Draw a fixed border around each printed page.

| | |
| - | - |
| **Type** | `object` |
| **Default** | not set |
| **Example** | `{ "enabled": true, "width": "1pt", "color": "#333", "style": "solid" }` |

Sub-keys:

| Key | Type | Default | Description |
| - | - | - | - |
| `enabled` | `boolean` | — | Activates the border |
| `width` | `string` | `"1pt"` | Border width |
| `color` | `string` | `"#333"` | Border color |
| `style` | `string` | `"solid"` | Border style (`solid`, `dashed`, `dotted`, etc.) |

Uses `position: fixed`, which repeats on every printed page.

Works in both Chromium and Firefox, unlike page numbering.

## Full Example

```json
{
  "theme": "solarized-light",
  "width": "100%",
  "hljs_theme": "github-dark",
  "print": {
    "page_numbers": true,
    "page_number_position": "bottom-center",
    "page_number_format": "{page-number} of {total-pages}",
    "margin": {
      "top": "24pt",
      "right": "24pt",
      "bottom": "24pt",
      "left": "24pt"
    },
    "page_borders": {
      "enabled": true,
      "width": "1pt",
      "color": "#333",
      "style": "solid"
    }
  }
}
```
