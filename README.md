# damnilo.github.io

Personal academic site for Danilo Nikić. GitHub Pages serves it from the `main` branch at <https://damnilo.github.io>.

The site is plain HTML and CSS. There is no build step and no Jekyll. The empty `.nojekyll` file tells Pages to publish the files as they are.

## Update the site

- Page text is in `index.html`. Styles are in `assets/css/site.css`.
- Profile photo: replace `assets/img/profile.jpg`. The header draws it as a 140px circle. The crop is tuned for this 200×200 photo: his face is centered, and the people at the left and right edges stay outside the circle. A replacement should be square and at least 200px on a side. If the framing is different, adjust the `transform` on `.portrait img` in `assets/css/site.css`.
- CV: replace `assets/cv/Danilo_Nikic_CV.pdf`. The header and the footer both link to that path.
- Project previews: `assets/img/projects/`, one PNG per repository, named after the repo.

To preview locally, from the repository root:

```bash
python3 -m http.server
```

Then open the URL the server prints. Push to `main` to update the live site.
