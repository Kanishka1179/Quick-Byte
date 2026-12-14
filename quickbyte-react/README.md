# QuickByte React app

The React version of QuickByte is built with React, React Router, and Vite.
For project-wide information and the static prototype, see the
[root README](../README.md).

## Development

From this directory, install the locked dependencies and run the development
server:

```sh
npm ci
npm run dev
```

Run the checks before sharing changes:

```sh
npm run lint
npm run build
```

Vite prints a local URL when the development server is ready. The app supports
the `/`, `/about`, `/contact`, `/login`, and `/signup` routes.

## Features

- Browse menu items by category or search by name and description.
- Add items to the cart, update quantities, and view the order total.
- Select a popular delivery location or request the browser's current location.
- Create a demo account and sign in using browser storage.

This front-end demo does not connect to a backend or payment provider. Account
data is stored in browser storage and must not be used for real credentials;
the cart is held in memory and resets on page refresh.
