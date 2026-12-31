# EDS ACCS Mesh

An Adobe API Mesh for Edge Delivery Services storefronts on Adobe Commerce as a Cloud Service. It passes
requests to the one Commerce GraphQL endpoint and caches the answers.

Demo Builder installs, builds and deploys it for a project. To run it yourself:

```bash
npm install
cp .env.example .env
npm run build
npm run create
```

`npm run build` writes `mesh.json` from `mesh.config.js`. `npm run create` makes the mesh the first time,
`npm run update` updates it, and `npm run status` shows its state.

## Settings

Set these in `.env`:

- `ACCS_GRAPHQL_ENDPOINT`
- `ACCS_WEBSITE_CODE`, `ACCS_STORE_CODE` and `ACCS_STORE_VIEW_CODE`
