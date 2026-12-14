# QuickByte

QuickByte is a food-delivery website project with a React app and an earlier
standalone HTML/CSS/JavaScript prototype.

## React app

The recommended version is in [`quickbyte-react/`](./quickbyte-react/). It
includes a browsable food menu, category filters, search, delivery-location
selection, a shopping cart, and login/sign-up pages.

### Run locally

1. Install [Node.js](https://nodejs.org/).
2. Open a terminal in `quickbyte-react`.
3. Install dependencies and start the development server:

   ```sh
   npm ci
   npm run dev
   ```

4. Open the local URL printed by Vite.

Useful checks:

```sh
npm run lint
npm run build
```

The React app uses React, React Router, and Vite. Its routes are `/`, `/about`,
`/contact`, `/login`, and `/signup`. Menu images are served from
`quickbyte-react/public/`.

## Static prototype

The project root also contains an earlier static version. Start at
[`updated_home.html`](./updated_home.html); its styles, scripts, images, and
other pages are alongside it. It does not need a package installation.

## Project structure

```text
.
├── quickbyte-react/       # React application and Vite configuration
│   ├── public/            # Food and branding images
│   └── src/               # Pages, components, and app state
├── updated_home.html      # Static prototype home page
├── about.html
├── contact.html
├── login.html
├── signup.html
├── scriptfinal.js
└── styles.css
```

## Demo limitations

This is a front-end demonstration: checkout does not process a real payment,
and there is no server or database. Demo account details are stored in browser
storage and are not suitable for real credentials. The React cart resets when
the page is refreshed.
