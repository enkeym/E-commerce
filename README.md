# E-commerce

A full-stack learning project that follows a purchase from product search to order history. Users can register, list products with images, manage a cart and place orders. Checkout records an order in SQLite. It does not process payments.

**React · Redux Toolkit · RTK Query · Vite · Express · Prisma · SQLite**

## Follow a request

| Layer | Where to look |
| --- | --- |
| Client | [RTK Query setup](client/src/app/services/api.js) configures the API origin, credentials, retries and cache tags. |
| API | [Express routes](server/routes/) connect the storefront to controllers for accounts, products, categories, carts and orders. |
| Checkout | [Cart operations](server/controllers/cartController.js) and [order handling](server/controllers/orderController.js) show how the API reads and writes the shopper's data. |
| Storage | The [Prisma schema](server/prisma/schema.prisma) defines the relationships. Product images are stored separately in `server/uploads/`. |

## Run locally

Use Node.js and Yarn Classic. Run the API and client in separate terminals from the repository root.

**API** — the following commands use a temporary signing secret for this shell. Signing in again is required after restarting with a different secret.

```sh
cd server
yarn install
export JWT_SECRET="$(node -p "require('node:crypto').randomBytes(32).toString('hex')")"
yarn migrate --name init
yarn generate
yarn start
```

Prisma creates `server/prisma/dev.db`. The API listens on port 5000 by default. For a persistent local signing secret, set `JWT_SECRET` in `server/.env`.

**Client** — set the API origin explicitly. The fallback in the client points to a remote host.

```sh
cd client
yarn install
VITE_API_URL=http://localhost:5000 yarn dev
```

Open [localhost:3000](http://localhost:3000). Register a test account, create a category and product, then add the product to your cart and place an order. Use sample data only.
