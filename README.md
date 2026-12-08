# weatherquant.github.io

Central public-facing Quarto publication website for Jason West's quantitative research.

## Local build

1. Install Quarto.
2. Run `quarto render` from this repository root.
3. Preview `docs/index.html` and all category pages.
4. Commit `docs/` and the QMD source files.
5. In GitHub repository Settings > Pages, select **Deploy from a branch**, branch **main**, folder **/docs**.

The repo must be named exactly `weatherquant.github.io` under the `weatherquant` account to publish at `https://weatherquant.github.io/`.

## Publication workflow

- Editable manuscripts, data and scripts stay in their source repositories.
- Copy validated HTML plus supporting assets into `publications/papers/<slug>/index.html` in this website source tree.
- Quarto's `resources` setting copies `publications/papers/**` to `docs/` on render.
- Add a `Read paper` link on the relevant category page **only after the HTML exists and renders correctly**.
- Include a link to the source repository in the HTML paper's reproducibility section.
- The existing investment site stays live and linked; no redirects are needed initially.

## Initial inventory

- Climate statistics and rainfall analyses: `analysis/*.qmd` in `australian-climate-extremes`
- Temperature homogenisation: 3 QMD files
- Rainfall teleconnections: 3 QMD files
- Agriculture: 2 QMD manuscripts
- Quantitative finance: existing tactical-investment-research website

The scaffold intentionally does not claim that the paper HTML copies have been published.
