# PSI Median Runner

**[Open the tool](https://ti-mak.github.io/psi-median-runner/)**: nothing to install.

One Google PageSpeed Insights test can be off by 10 points or more. This page runs the test several times for mobile and desktop, then reports the **median** of each metric and how much the runs varied.

![PSI Median Runner: a page address box, a choice of 3 or 5 runs, mobile and desktop, and an API key box](docs/screenshot.png)

## What it does

- 3 or 5 runs per device, with mobile and desktop side by side. You can cancel while it runs.
- Median score, plus the median and range of FCP, LCP, TBT, CLS and Speed Index.
- A stability rating (Stable / Some variance / Unstable) and the metric that moved most.
- Real-user data from the Chrome UX Report, when the site has it.
- "Where the weight comes from": requests, transfer size, unused code and JavaScript time, grouped by plugin, theme or third-party service.
- Fixes ranked by impact. Only issues that failed in at least half the runs are listed.
- The most representative run, to open in Lighthouse Viewer or download.
- A results report to download. It never includes your API key.
- A warning when Google served a run from its cache.

## Use it

1. Get a free PageSpeed Insights API key: Google Cloud Console → Credentials → Create credentials → API key. Restrict it to the PageSpeed Insights API.
2. Open [the tool](https://ti-mak.github.io/psi-median-runner/), or download this repo and open `index.html`.
3. Paste a page address and your key, then click **Run tests**.

Your key is stored only in your own browser and sent only to Google's API.

## Themes

Pick Orange or Blue, light or dark, from the top bar. Your choice is remembered, and downloaded reports use the theme you're viewing.

To add a colour theme, add an entry to `BRANDS` in `index.html` and a dark and a light CSS block for `:root[data-brand="your-id"]`.

## Licence

[MIT](LICENSE). Made by [Timak](https://github.com/ti-mak).
