# Clare Stokolosa — The Lives of Objects

Exhibition catalog and printable price list for New York City. Both views use the same 58 entries in artworks.json. Prices use Clare’s current USD shop listings where available, without any additional fee. Inventory prices are retained only where no shop listing is available.

## Edit artworks

Open artworks.json on GitHub, click the pencil, edit, and commit to main. GitHub Pages updates after its deployment finishes; a hard refresh may be needed to see the latest version. No ChatGPT subscription is needed.

Each artwork has a unique SKU, title, price_usd (a number without a currency symbol), medium, size_unframed, size_framed, image_url, product_url, and visible. Dimensions are in inches. Use visible: "no" to hide an entry. Upload artwork images into images/ and use a relative path such as ./images/CS061.jpg. Keep JSON punctuation intact. Do not add sold pieces or duplicate SKUs.

## Show settings

Edit show.json to change the exhibit title, subtitle, currency, price field, or QR filename. This show uses USD and price_usd. Search supports titles and SKUs; sorting defaults to numeric SKU order. The print button prints the full catalog regardless of search results.

## Printable list and QR

The printable catalog retains the previous exhibition's 12-point text and uniform rows, ascending SKU order, repeated headings, and page numbers. The current 58 artworks fit into three A4 pages, filling each page before starting the next. Select A4 paper, 100% scale, and disable the browser's own headers and footers.

The QR at the top right is a clearly labeled, non-scannable placeholder. When the final URL is known, replace **qr-code.png** in the repository root with your new PNG QR image and commit. Keep the exact filename; no code or settings edits are needed. The print action requests a fresh QR image each time.

## GitHub Pages and moving to Clare's account

In Settings → Pages, select Deploy from a branch, main, and / (root), then Save. The expected project address is https://fliou0704.github.io/clare-objects/ after deployment succeeds.

Copy all project files into a repository on Clare's account and enable Pages there. Relative paths keep this catalog portable. Generate a new QR for her final address and replace qr-code.png. Updates to separate repository copies are independent.

## Images and review notes

The purple signature is clare-logo.png. Artwork images are display-size copies. Right-click, touch saving, and dragging are discouraged on artwork images, but screenshots and direct-file access remain possible.

CS148 and CS346 use inventory details because they were not returned by the current public shop feed. Confirm their availability before the show. CS358 and CS370 now use the product-page dimensions: 9 x 12 inches unframed, 12 x 15 framed. CS379 has been replaced by the verified CS487 listing. CS509 uses the current $105 shop price. CS583, CS584, CS585, CS586, CS587, CS589, and CS590 could not be verified in the shop or inventory and have not been added. Do not upload original inventory spreadsheets or private notes.
