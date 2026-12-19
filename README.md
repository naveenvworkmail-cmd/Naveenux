# Naveen V — Portfolio

This is the static GitHub Pages build of the latest portfolio. There is no build step, package installation, or backend required.

## Publish on GitHub Pages

1. Extract the ZIP. Open the extracted **Naveen-Portfolio-GitHub** folder.
2. Upload the contents (not the ZIP and not the enclosing folder) to the root of your GitHub repository. Preserve the entire **assets** folder and its subfolders. Ensure **index.html** and **.nojekyll** are at the root. If replacing an existing site, replace its old index.html.
3. Commit the files to the branch you want to publish (normally **main**).
4. In the repository, go to **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**. Choose **main** and **/(root)**, then click **Save**.
6. After deployment, open the website URL displayed in the Pages settings (usually https://USERNAME.github.io/REPOSITORY/).

Official setup guide: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Portfolio

- Landing page and responsive navigation
- Portfolio Works and the responsive all-projects gallery
- Analytic AI — Generative Journey Automation
- AI-powered Sales Dashboard
- Design System
- Chargeasy
- Case study back navigation, project-to-project carousels, contact and resume download

All case studies remain in index.html using the original hash routing and embedded page architecture. All original raster images, SVG image files, fonts and resume are stored locally under assets/. Inline SVG icons and interface markup remain in the original HTML. Asset references are relative so the site works under a GitHub Pages repository path.

## Local preview

For an HTTP preview, open a terminal in this directory and run:

    python -m http.server 8000

Then open http://localhost:8000/ in a browser.
