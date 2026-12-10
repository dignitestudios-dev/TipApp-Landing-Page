# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Marketing site for the PERKS tipping app, plus a web donation checkout. React 18 + Vite 6 + Tailwind CSS v4, plain JavaScript (JSX). `README.md` is the unmodified Vite template.

## Commands

```bash
npm install
npm run dev       # Vite dev server
npm run build     # production build to dist/
npm run preview   # serve the built output
npm run lint      # eslint .
npx eslint src/pages/Card/Card.jsx   # lint one file
```

There is no test framework or test suite.

Deployed on Vercel; `vercel.json` rewrites every path to `index.html` for client-side routing.

## Architecture

**Provider stack** (`src/main.jsx`): Stripe `<Elements>` → `GlobalContextProvider` → toaster + `<App>`. The Stripe publishable test key is hardcoded here; the `loadStripe` call in `App.jsx` is unused. There are no env files.

**Routing** (`src/routes/Routes.jsx`): every page is registered here and wrapped as `<Layout pages={<Page />} />` (`src/global/Layout.jsx` adds the navbar and footer). Only the 404 route skips `Layout`. Layout makes its own inner `div` the scroll container, not `window`.

**Folders:** `src/pages/<Name>/` is the route-level composition, `src/components/<Name>/` holds that page's sections, and `src/global/` holds shared chrome (navbar, footer, hero, carousel). The `/future/*` routes are the feature pages linked from the navbar's "Features" dropdown, whose entries are defined inline in `Navbar.jsx`; the top-level links are in `src/constent/NavbarLink.js` (the folder name is misspelled).

**Theming:** light/dark is a `theme` string in `GlobalContext`, not Tailwind's `dark:` variant. Components branch on it with ternaries for both classes and image paths (assets usually come in pairs such as `x.png` / `x-dark.png` under `public/<feature>/`). The theme is not persisted across reloads.

**Styling:** Tailwind v4 through `@tailwindcss/vite`, so there is no `tailwind.config.js`. Custom classes and keyframes are in `src/index.css` and `src/App.css`. Brand colors are written as arbitrary values (`#03C6DB`, `#0390A0`, dark background `#002428`).

## Donation checkout

The only part of the site that talks to the backend (`https://api.the-perksapp.com`):

1. `/donation/:id/:token/:userid` (`pages/Donation`): `id` is the post, `token` is the bearer token. The user picks an amount.
2. `/payment-options`: chooses a method and forwards the same state.
3. `/card`, `/venmo`, `/cashapp`, `/wallets`: each posts multipart `FormData` to `/donations` with its own `method` value. Card also manages saved cards through `/paymentMethods`; Venmo and Cash App require a receipt image upload.

`{ selectedAmount, anonymous, token, id, data }` travels between these pages only in React Router `location.state`, so steps 2 and 3 cannot be opened directly. A new field has to be passed along at every hop.

`components/PaymentForm.jsx` is not used by this flow; `Card.jsx` uses Stripe's `CardElement` itself.

## API access and its traps

- Live pages import plain `axios`, hardcode the full API URL and set `Authorization` per request. GETs often use `useApi(path, token)` from `src/hooks/api/Get.jsx`, which returns `res.data.data ?? res.data`. It does nothing without a token and `loading` then stays `true`.
- `src/axios.js` (device fingerprint headers, 401 handling) is not usable as written: its default export is an async factory, not an axios instance, and it calls `ErrorToast` without importing it. `src/hooks/api/Post.jsx` calls `.post` on that export and nothing imports those hooks. Fix both before building on either.
- Toasts come from `src/components/global/Toaster.jsx`. `src/components/Toaster.jsx` is a second, unmounted copy.
