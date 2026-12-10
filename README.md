# Pardon My Smoke

Website prototype for **Pardon My Smoke** — Florida-based urban cigar lifestyle & streetwear brand.

## 1. Add Real Shirt & Product Photos
Upload your product photos into the `images/` folder using the product ID as the filename (e.g. `images/hd01.jpg`, `images/te01.jpg` — see `images/README.md` for the full list).
- Any item with an uploaded photo automatically displays the real photo.
- Any item without a photo yet cleanly falls back to the styled placeholder graphic.

## 2. Manage Inventory (Choose Either Option)

### Option A: Edit `inventory.json` directly on GitHub
Open `inventory.json` and click the pencil icon to update prices, `stock` counts (`0` automatically marks an item **Sold Out**), `sizes`, `image` paths, or add new drops.

### Option B: Manage Inventory in Google Sheets (No Code)
1. Create a new Google Sheet and go to **File → Import → Upload** → choose `inventory-template.csv`.
2. Go to **File → Share → Publish to web**, choose your sheet and **Comma-separated values (.csv)**, and copy the published URL.
3. Paste that URL into `settings.sheetCsvUrl` inside `inventory.json`.
4. Whenever you edit stock, prices, or add rows in Google Sheets, the live website updates automatically.

## 3. Connect Square Checkout Links
- **Per-product checkout:** Create a Square Payment Link in Square Dashboard and paste it into `squareLink` for that item (in `inventory.json` or your Google Sheet). A **"Buy Now with Square"** button will appear in the product modal.
- **Storewide / Bag checkout:** Paste your Square Online store or general checkout link into `settings.squareCheckoutUrl` in `inventory.json`.
