# Chenji website

The public site for Chenji, an Android money app that reads M-PESA, bank and savings SMS on the phone and sorts spending. Static HTML and CSS, served by GitHub Pages.

- `index.html`: the home page. Every phone screen on it is drawn in HTML with made-up figures (the app blocks screenshots, and no real data is ever used).
- `privacy.html`, `terms.html`: built from `docs/PRIVACY.md` and `docs/TERMS.md` in the app's repo.
- The Download button points to `releases/latest/download/chenji.apk`. To ship an update, build a signed release in the app repo and attach it to a new GitHub release as `chenji.apk`.
- `assets/`: the design kit the page is built on.

Not affiliated with Safaricom, M-PESA or any bank. Not financial advice.
