# keyboards-story

A slideshow (diaporama) built with [reveal.js](https://revealjs.com/) and [Vite](https://vitejs.dev/), telling the story *"Comment j'ai cassé mon clavier en 2"* (How I broke my keyboard in two). The slides are authored in Markdown files located under `slides/` and are loaded into the presentation by reveal.js.

## Requirements

- [pnpm](https://pnpm.io/) (the project pins `pnpm@10.33.2` via `packageManager`)

## Installation

```sh
pnpm install
```

## Usage

This project uses pnpm as its package manager, so use `pnpm` to run the scripts:

- **Start the development server** (with hot reload):

  ```sh
  pnpm dev
  ```

  Then open the URL printed in the terminal (usually `http://localhost:5173`).

- **Build for production**: type-checks with TypeScript and bundles the app into `dist/`:

  ```sh
  pnpm build
  ```

- **Format the codebase** with Prettier:

  ```sh
  pnpm format
  ```

## Navigation

Navigate the presentation with the arrow keys, `Space`/`Page Up`/`Page Down`, `Home`/`End`, or by clicking between slides.
