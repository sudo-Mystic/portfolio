# Rishabh Bohra’s portfolio

[Live portfolio](https://sudo-mystic.github.io/portfolio/)

Project descriptions, links and case study text live in `source/projects.py`. The shared page layout and page-specific content live in `build.py`. The site uses a deliberately old-web, late-1990s personal-homepage presentation: browser-default serif type, plain blue links, simple borders and a fixed-width document feel. The visual layer is in `assets/retro.css`.

Run `python3 build.py` after editing the source and commit the generated HTML and sitemap alongside it. Use `python3 build.py --check` to check that the published files match the source. No Python packages are required.

GitHub Pages serves the committed files from `main`. To preview the main pages locally, run `python3 -m http.server 8000` from the repository root and open `http://localhost:8000/`.

[Codicons](https://github.com/microsoft/vscode-codicons) by Microsoft are used under [CC BY 4.0](assets/LICENSE-Codicons.txt). The font is subset to the icons used by the editor.
