# ShopSphere — Full-Stack Product Catalog

A responsive catalog application with a React frontend, client-side routing, Express REST API, search, category filters, product detail pages and a simple cart counter.

## Structure
- `client/` React + Vite frontend
- `server/` Express API and product data

## Run locally
### API
```bash
cd server
npm install
npm run dev
```
Runs on http://localhost:5000.
### Frontend
In a second terminal:
```bash
cd client
npm install
npm run dev
```
Open the Vite URL displayed in terminal.

## Deployment
Deploy the `server` folder to Render as a Node service (Build command: `npm install`; Start command: `npm start`). Deploy `client` to Vercel (Root Directory: `client`; Build command: `npm run build`; Output directory: `dist`). Set `VITE_API_URL` on Vercel to the deployed API base URL, e.g. `https://your-api.onrender.com` (no trailing slash), then redeploy.

## API
- `GET /api/products`
- `GET /api/products/:id`
