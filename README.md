# Conactivy, Android app design (clickable prototype)

A static website with every screen of the app design. No build step, no dependencies.

- `index.html` lists all screens by journey row. Start with "Start the prototype".
- `screens/` one page per screen. Buttons link to the next screen.
- `assets/` placeholder photos. `thumbs/` preview images for the index.

## Put it online with GitHub Pages
1. Create a GitHub repository and push this folder to it (the files in this folder at the top level of the repo).
2. On GitHub open **Settings, Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and Save.
4. After a minute the site is at `https://YOUR-NAME.github.io/REPOSITORY-NAME/`. Send that link to the client.

If the repository is private, GitHub Pages needs a paid GitHub plan. Use a public repository or another host (Netlify, Cloudflare Pages) otherwise.

## Notes
- Fonts (Bricolage Grotesque and Instrument Sans) load from Google Fonts, so the viewer needs internet.
- Photos are stock placeholders. Replace them before using anything outside a design review.
- Screens are design mockups. Inputs, toggles and payments don't do anything.

## Admin dashboard (working demo)
`admin/index.html` is a working admin dashboard in plain HTML, CSS and JavaScript. Open it from the link on the home page.
- Sign in with the sample Google accounts: Owner, Support, Finance (each sees and can do different things), or an account that is not allowed.
- Approve or reject businesses, Heatwaves, sponsored ads, locations and challenges. Handle reports and flagged scans, refunds, account requests, awards, packages and prices, ad rules, data and privacy limits, feature switches and maintenance mode.
- Every action is written to the audit log. Tables have search, filters, sorting, paging and CSV export.
- Sample data is kept in your browser only (localStorage). "Reset demo data" on the Overview page restores it.
