# Cancionero de posadas

Static copy of the public songbook site, including its Spanish and English PDF downloads.

## Deploy with GitHub Pages

1. Push this folder to the `main` branch of a GitHub repository.
2. In the repository settings, open **Pages** and select **GitHub Actions** as the build and deployment source.
3. The workflow in `.github/workflows/pages.yml` deploys the site on each push to `main`.

There is no build step or external runtime dependency. The source HTML includes a `noindex,nofollow` directive copied from the original site, so search engines are asked not to index the page.
