# justcss 

A lightweight CSS reset that normalizes cross-browser defaults, box sizing, typography, and form controls while keeping your styles predictable.

## Features

- **Box-sizing reset:** Applies `box-sizing: border-box` across elements and pseudo-elements (`::before`, `::after`).
- **Document & body defaults:** Sets `line-height: 1.15`, `-webkit-text-size-adjust: 100%`, and `tab-size: 4` on `html`, and removes default margin on `body`.
- **Typography & inline elements:** Normalizes `b`/`strong`, monospace fonts (`code`, `kbd`, `samp`, `pre`), `small`, and `sub`/`sup` positioning.
- **Tables & form controls:** Matches table border color to `currentcolor` and normalizes `button`, `input`, `optgroup`, `select`, `textarea`, `legend`, `progress`, `[type='search']`, and `summary`.

## Installation

```bash
npm install @hsanjaballi/justcss
```

## Usage

### In CSS

Import it at the top of your main stylesheet before your own styles:

```css
@import "@hsanjaballi/justcss";
```

### In JavaScript / TypeScript Entry Points

If your bundler supports CSS imports (such as Vite, Webpack, or Next.js), import it in your entry file:

```js
import "@hsanjaballi/justcss";
```

### Importing Specific Entry Points

```css
@import "@hsanjaballi/justcss/normalize.css";
```

## License

MIT
