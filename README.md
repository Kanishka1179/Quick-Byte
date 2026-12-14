# QuickByte

QuickByte is a food-delivery website demo. It contains a React single-page app
for browsing a menu and building a cart, plus an earlier standalone
HTML/CSS/JavaScript prototype.

The React app is the recommended version for development. It uses sample menu
data and runs entirely in the browser; it is not connected to a restaurant,
delivery service, or payment provider.

## Features

- **Browse the menu:** view sample dishes with descriptions, prices, images,
  restaurant labels, and estimated preparation times.
- **Filter and search:** filter by category or search the menu by item name,
  description, restaurant label, or category.
- **Choose a delivery location:** select a suggested location, type one into
  the location field, or request the browser's current coordinates.
- **Manage a cart:** add dishes, change quantities, remove items, and see the
  running total and item count.
- **Try the account screens:** create a demo account, sign in, and sign out.
- **Navigate the site:** visit the home, about, contact, login, and sign-up
  pages using the shared React app layout.

## Run the React app

### Requirements

- Node.js 20.19+ or 22.12+
- npm (included with Node.js)

### Install and start

From the repository root, run:

```sh
cd quickbyte-react
npm ci
npm run dev
```

Vite prints a local development URL in the terminal. Open that URL in a
browser; the server updates the page as you edit the source.

### Available commands

Run these commands from `quickbyte-react/`:

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local Vite development server. |
| `npm run build` | Create the optimized production bundle in `dist/`. |
| `npm run preview` | Serve the production bundle locally for a quick check. |
| `npm run lint` | Run ESLint on the React project. |

## Pages and routes

| Route | Page |
| --- | --- |
| `/` | Menu, category filters, search, and delivery-location selection. |
| `/about` | Information about QuickByte. |
| `/contact` | Contact information and form. |
| `/login` | Demo sign-in page. |
| `/signup` | Demo account registration page. |

Unknown routes currently return the home page.

## How the React app is organized

```text
quickbyte-react/
├── public/                 # Food photos, logos, and other static assets
├── src/
│   ├── components/         # Shared page layout and cart sidebar
│   ├── pages/              # Home, about, contact, login, and signup pages
│   ├── App.jsx              # Route definitions
│   ├── AuthContext.jsx      # Demo account and current-user state
│   ├── CartContext.jsx      # Cart items, quantities, totals, and checkout
│   └── styles.css           # Main app styles
├── index.html
└── package.json
```

The menu is currently defined as sample data in `src/pages/HomePage.jsx`.
Shared account and cart state is provided through React context. Images in
`public/` are served from the site root, so a file such as
`public/Margherita-Pizza.webp` is referenced as `/Margherita-Pizza.webp`.

## Static HTML prototype

The repository root also contains a no-build prototype. Open
[`updated_home.html`](./updated_home.html) in a browser to view its menu. The
related pages are `about.html`, `contact.html`, `login.html`, and `signup.html`;
the prototype's shared styling and menu/cart behavior are in `styles.css` and
`scriptfinal.js`. Keep the image files beside these pages so their relative
image paths resolve.

## Demo behavior and limitations

- There is no backend, database, restaurant inventory, order tracking, or real
  payment processing. Checkout only displays a confirmation in the browser.
- Demo account data is stored in browser `localStorage`, including passwords.
  Do not use real or reused passwords; this is not production authentication.
- The React cart is kept in memory and resets when the page is refreshed.
- Current-location selection requires browser permission and a supported
  browser context. The app displays coordinates; it does not convert them to a
  street address.
- Search and location selection operate on the sample data and do not contact
  an external service.

## Technology

- React 19 and React Router
- Vite 7
- JavaScript, HTML, and CSS
