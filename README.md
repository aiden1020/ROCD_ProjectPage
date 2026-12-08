# Research project page

Open `index.html` directly, or serve this folder:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then visit http://127.0.0.1:8000.

The page uses the original `rocd_demo.mp4`, the paper abstract, and original research figures. Table 2 and Table 3 sit side by side on desktop and stack below 900px. Wide tables scroll horizontally on smaller screens. Table 5 contains OVO-Bench closed-loop QA results. Table data comes from `sec/06_experiments.tex` and `sec/10_appendix_ovo.tex` in the supplied research folder.

No build step or external dependencies. Paper and GitHub are disabled “coming soon” buttons in `index.html`. Replace them with anchors linking to arXiv and GitHub when available.

## GitHub Pages

Published from the root of the `main` branch. Push changes to `main` to update the website. The unpublished paper PDF is excluded while the Paper button is marked coming soon.
