# Azure Static Website on Blob Storage

A lightweight static website hosted by Azure Blob Storage. The project demonstrates static website hosting, a shared responsive design, and a custom not-found page without a virtual machine or application server.

## Project files

| File | Purpose |
| --- | --- |
| [`index.html`](index.html) | Homepage and overview of the hosting setup |
| [`404.html`](404.html) | Custom page for missing content |
| [`style.css`](style.css) | Shared light-theme styles for both HTML pages |

Both HTML pages load `style.css`. The homepage links to the custom error page and tests the configured missing-page route; the error page links back to the homepage.

## How it works

1. Enable **Static website** on an Azure Storage Account.
2. Azure creates the special `$web` container and provides a static website endpoint.
3. Upload the site files to the root of `$web`.
4. Set `index.html` as the index document and `404.html` as the error document.
5. Visitors receive the files directly from Azure Storage; the browser renders the HTML and CSS.

The site has no runtime backend or third-party font dependency. HTTPS is available at the Azure static website endpoint. Storage, redundancy, and data-transfer charges depend on the account configuration and usage.

## Deploy with the Azure portal

1. Create or select a Storage Account that supports the static website feature.
2. In the account, open **Data management → Static website** and select **Enabled**.
3. Enter `index.html` for the index document and `404.html` for the error document, then save.
4. Open the **$web** container and upload `index.html`, `404.html`, and `style.css` to its root (not inside a subfolder).
5. Open the static website endpoint shown in the Static website settings.

## Run locally

From this directory, start a local static file server:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/>. To preview the error page itself, open <http://localhost:8000/404.html>. A basic local server does not automatically use `404.html` for missing routes; verify custom missing-route handling after deployment.

## Verify the deployment

- The endpoint root displays the homepage and its shared styling.
- `/style.css` loads successfully.
- `/404.html` displays the custom error page and its styling.
- A URL that does not exist displays the custom 404 page after `404.html` is configured as the error document.
- The homepage and error page navigation links return to valid site pages.

## Notes

- The `Standard LRS` label on the homepage describes an example redundancy configuration; it does not provision or verify an account.
- Azure Blob Storage static website hosting serves static content. It does not provide server-side application execution or built-in authentication for the public website endpoint.
- For a production custom domain, CDN, or additional security requirements, evaluate Azure services designed for those needs.
