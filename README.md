# ezapp.store

GitHub Pages deployment for the EZ Apps website at **https://ezapp.store/**.

The website, APKs, source archives and catalog are generated from the reviewed
`public/` directory in [SilverShadow321/EZApps](https://github.com/SilverShadow321/EZApps).
Do not maintain a separate catalog here. The deployment verifies the published
files before hosting them and can use an exact source commit.

Existing installed stores keep their canonical update endpoint at
`https://silvershadow321.github.io/EZApps/repo`. The original Pages site must not
be assigned this custom domain or redirected, because older clients use it.

Run the **Publish ezapp.store** workflow after publishing changes in EZApps.
The `source_ref` input accepts the published EZApps commit; its default is `main`.
The EZApps publication workflow on the maintainer's PC dispatches this workflow.

The custom domain is configured in this repository's GitHub Pages settings.
DNS is managed at IONOS. Preserve mail, domain-verification and unrelated records.
Use GitHub's [custom-domain documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
for current DNS requirements.
