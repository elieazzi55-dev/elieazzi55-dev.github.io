# Clean Energy HHO website: static version for GitHub Pages

This folder is the finished website. It needs no build step.

## Deploy on GitHub Pages

1. Create a new repository on GitHub.
   - Easiest: name it `<your-username>.github.io`.
   - Or use any name together with your own domain (see step 4).
2. Upload everything in this folder to the root of the repository,
   including the hidden `.nojekyll` file. Then commit.
3. In the repository go to Settings > Pages.
   Under "Build and deployment" choose "Deploy from a branch",
   pick the `main` branch and the `/ (root)` folder, then Save.
4. Own domain (recommended, e.g. cleanenergyhho.com): in Settings > Pages
   enter it under "Custom domain", then add the DNS records GitHub shows you
   at your domain provider.

The site must be served at the root of its address (`https://name.github.io/`
or `https://your-domain.com/`). It will not work inside a sub-folder such as
`https://name.github.io/clean-energy/`.

The favicon and the social share image are loaded from Higgsfield's image
server; everything else is in this folder.
