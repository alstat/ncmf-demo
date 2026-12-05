# NCMF interactive statistics workshop

A browser companion to the NCMF Beamer deck. It uses fictional examples to illustrate sampling, chart selection, hypothesis testing, correlation, regression, approvals, and demand forecasting. The eight hypothesis-testing tabs follow the presentation from the raw cases to a two-sided decision. Move sliders, rerun simulations, toggle the histogram in bell-curve illustrations, or reveal answers to teach each concept at your own pace.

## Preview

Open `public/index.html` directly, or serve it from the repository root:

```sh
python3 -m http.server 8000 --directory public
```

Go to <http://localhost:8000/>. In [Watch the bell curve emerge](http://localhost:8000/#normal-grow), click **Add samples** to grow one simulated sample from 10 to 5,000 cases and compare the histogram with a fixed normal curve. Turn on **Show individual data points** to see each case as a dot on the same time axis. You can link directly to any tab, for example `/#hist-build` or `/#t-decision`. Arrow keys navigate the tab list. No installation, account, external libraries, or uploaded data are required to use the demo. The three knowledge checkpoints follow their topics in the same order as the slides: sampling, charts, and hypothesis testing. Their answers require a presenter PIN in the interface. Because the demo is static, this is a presentation cue, not secure access control.

## Deploy on Vercel

1. Push the project to the `ncmf-demo` GitHub repository.
2. In Vercel, select **Add New → Project** and import `ncmf-demo` with the repository root as the root directory.
3. Deploy. `vercel.json` serves the `public/` directory as a static site; no build step or environment variables are needed.

All application code is in `public/index.html`. The data are fictional or simulated and all calculations run locally in the browser.
