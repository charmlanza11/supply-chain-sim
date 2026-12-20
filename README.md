# Supply chain practice sim

A small browser game for practising a two-model phone supply chain: pick product options, check the team's demand forecasts, order from a near supplier (PrettyClose, from May) and a far supplier (FarFarAway, from July), then advance month by month from January to December and see your profit and margin.

It is one file, `index.html`, with no build step and no server. Progress is saved in your browser.

## Play it

- **On your computer:** double-click `index.html`.
- **Online with GitHub Pages:**
  1. Put `index.html` and this README in a GitHub repository.
  2. On GitHub, open the repository's **Settings → Pages**.
  3. Under **Build and deployment**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
  4. After a minute, the game is at `https://<your-username>.github.io/<repository-name>/`.

## Change the numbers

All the game's numbers are near the top of the `<script>` in `index.html`:

- `BASE`: price, cost and each team member's demand forecast for Model A and B
- `OPTS`: each design option's price change, cost change and demand change per team member
- `CAP`: supplier capacity, `FIXED`: setup + CELLDEX cost, `CO`: cost of a change order, `PCX`: PrettyClose's extra cost per phone

Markdown price (90% of cost for A, 30% for B) and holding cost (3% of cost a month) are practice estimates, set in the `econ()` function.
