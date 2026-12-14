# XYZ — Trading Platform Homepage

A single-page marketing homepage for the XYZ trading platform (forex, stocks, indices, commodities and ETFs).

## What's inside

- `index.html` — the complete homepage: markup, styles and scripts in one file. No build step and no dependencies.

Fonts (Inter and Instrument Serif) load from Google Fonts.

## Features

- Premium light theme by default, with a dark theme toggle (the choice is remembered per visitor).
- Hero with an animated candlestick background and an interactive 3D orbit menu: it auto-rotates, can be dragged in any direction with mouse or touch, and every card links to its section.
- Scroll-driven laptop opening animation in the Product Tour.
- Scroll reveal animations, hover effects, a responsive layout and a mobile menu.
- Respects `prefers-reduced-motion`.

## Deploy with GitHub Pages

1. Add `index.html` (and this README) to the root of your repository and push.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your branch (for example `main`) and the `/ (root)` folder, and save.
4. Your site will be published at `https://<your-username>.github.io/<repository-name>/`.

You can also open `index.html` directly in a browser.

## Before going live

- Replace the placeholder contact details in the footer (`[support@yourdomain.com]`, `[+00 000 000 0000]`, `[Company address]`).
- Menu items and cards link to sections on this page (`#markets`, `#platform`, `#tools` and so on). When you add inner pages, update those `href` values to point at them.
- Confirm that the security features listed (encrypted connections, two-factor authentication, identity verification) match your platform.
- All prices, balances and positions in the interface previews are illustrative sample data.
- The scroll-linked laptop animation and scroll reveals use CSS scroll-driven animations (Chrome, Edge and recent Safari). Other browsers show the final state without the motion.
