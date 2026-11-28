# Hearth & Home — Home Inventory Management System

A polished, responsive, front-end demonstration website for a household inventory management system. Built with HTML, CSS and vanilla JavaScript so it can be deployed directly to Vercel or opened locally without installing dependencies.

## Demo features
- Inventory overview with summary cards and estimated household purchase value.
- Fixed sample household inventory (24 realistic records across 8 categories).
- Search by item name, brand, category or item ID.
- Filter by category and availability (In stock, Low stock, Out of stock).
- Paginated inventory table and item detail pop-up.
- Category overview, low-stock attention panel and recent activity feed.
- Export the complete fixed dataset as a CSV file.
- Responsive layout for desktop, tablet and mobile.

## Important demo note
All inventory records and dashboard figures are simulated, fixed demonstration data. The website is read-only: it does not have a backend, database, login, or persistent data entry. This is intentional for a sample project presentation.

## Run locally
1. Extract the ZIP file.
2. Open `index.html` in a browser.

Optional: run a local static server from this folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy to Vercel
1. Sign in to Vercel and choose **Add New → Project**.
2. Import the GitHub repository containing these files, or use the Vercel CLI from this folder.
3. Select **Other** as the framework preset (no build command required).
4. Set the output directory to `.` (or leave the default static output setting).
5. Deploy. `index.html` is the entry page.

## Project structure
- `index.html` — page structure and content sections
- `styles.css` — responsive styling and the requested forest-green / sage colour palette
- `app.js` — fixed sample dataset and front-end interactions
