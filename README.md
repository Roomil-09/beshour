# BeShour website (v1 draft)

Single-page, mobile-first site for **Nonchucks by BeShour**. Plain HTML, CSS and JavaScript. No build step, no framework, so it can be opened directly or hosted free on Netlify, Vercel or GitHub Pages.

## Open it
Double-click `index.html`. Everything works locally, including the 3D story, except the Google Sheet saving, which needs the setup below.

## 3D scroll story
The top of the page is a pinned 3D scene of `models/Nonchucks.glb` that moves as you scroll, in six chapters: brand, reveal, parts, open, roll, order call. Then the model flies off and the normal page continues.
- Chapter text: `story` in `js/content.js`.
- 3D motion per chapter: the `KEYFRAMES` table in `src/scene.js`.
- The exploded view (parts pulling apart) is **off** by default because it shows inner construction. Turn on with `showExplodedView: true` in `content.js` once the patent/design filing is done.

After changing `src/scene.js`, rebuild (needs Node.js once: `npm install`):
- `npm run build` rebuilds `js/scene.bundle.js`
- If the model changes, replace `models/Nonchucks.glb` and run `npm run model` (makes the copy used when the page is opened by double-click).

On a real host (Netlify/Vercel) the page loads the `.glb` file directly; `js/model-data.js` is only used for double-click viewing.

## Day-to-day edits (no coding)
Open **`js/content.js`** in any text editor (Notepad is fine). It holds:
- WhatsApp number, Instagram handle
- Founding price, regular price, batch size, **units sold** (update by hand)
- `inStock: false` to switch the site to a sold-out / waitlist state
- Video links, FAQ, About text, hero text
- `paymentLink` to show a "Pay now" button once Razorpay/UPI is ready

## Orders
The form checks the details, saves them to a Google Sheet (if `orderSheetUrl` is set) and opens WhatsApp with a pre-filled message. Orders also record where the buyer came from (`?utm_source=instagram` links, or Instagram's in-app browser).
Overseas buyers pick "Outside India" and send an enquiry instead.
To set up the sheet, follow the steps at the top of `apps-script/order-sheet.gs`.

Later, a payment gateway can be added in the form's submit step in `js/main.js` without changing the page layout.

## Logo
`images/logo-*.svg` (full logo) and `images/icon-*.svg` (mark only) in cream, green, black and white were traced from the logo image shared on 8 Dec 2026. When the designer's final SVGs arrive, drop them in with the same file names.

## Still to replace
- WhatsApp number in `js/content.js` (currently a placeholder)
- Founder photo in the About section (look for `PHOTO NEEDED` in `index.html`)
- How-to video IDs in `js/content.js`
- Fonts, once final (two variables at the top of `css/style.css` plus the font link in each page)
- Product images in `images/` are renders of the 3D model; swap in real photos when ready

## Review before launch
- Policy pages in `policies/` are written in plain language, but the dispatch time (2 to 3 days), delivery time (5 to 8 days), free India shipping, 7-day returns and refund timing were assumptions. Confirm or edit them.
- Confirm design registration / provisional patent filing status before the site is public.
- Keep the legal entity name out until the business structure is decided.

## Deploy (free)
- **Netlify**: drag this whole folder onto app.netlify.com/drop, then connect beshour.in under Domain settings. `netlify.toml` sets caching and security headers.
- **Vercel**: import the folder or repo; `vercel.json` does the same.
- Not needed on the live site: `src/`, `package.json`, `apps-script/`, `js/model-data.js` (only used when opening the file by double-click). They do no harm if uploaded.
