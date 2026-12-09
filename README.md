# perpetual-parking

A home for Mattie's joke websites. Each site lives in its own folder and is served by GitHub Pages at `https://importmattie.github.io/perpetual-parking/<folder>/`.

## Our Lady of Perpetual Parking

Two parody parish websites (everyone in them is invented), plus a landing page:

| Path | What it is |
|---|---|
| [`/`](https://importmattie.github.io/perpetual-parking/) | Landing page linking to both sites |
| [`/beric/`](https://importmattie.github.io/perpetual-parking/beric/) | Monsignor Beric's vanity site |
| [`/plum/`](https://importmattie.github.io/perpetual-parking/plum/) | Fr. Desmond Plum's brief response |

Each page is a single self-contained HTML file with no build step. The only outside requests are for Google Fonts. The sites link to each other with relative paths (`../beric/`), so keep the folder layout as it is. The empty `.nojekyll` file tells GitHub Pages to serve the files as they are, without running Jekyll.
