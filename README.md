# 1000+ English Phrasal Verbs: website

The website of the iOS app **1000+ English Phrasal Verbs**, served by GitHub Pages:

- Home (the App Store marketing URL): https://vt921102.github.io/phrasal-verb-site/
- Support (the App Store support URL): https://vt921102.github.io/phrasal-verb-site/support.html
- Privacy policy: https://vt921102.github.io/phrasal-verb-site/privacy.html

Plain HTML and CSS, with no build step, no external fonts and no scripts, so the site itself tracks nothing either. `home.css` styles the home page; `style.css` styles the support page and the privacy policy.

The screenshots in `screens/` are web-sized copies of the English App Store screenshots in the app repo (`AppStore/Screenshots/en-US`).

## When the app is live

The home page says "Coming soon to the App Store" in two places. Once the app is approved:

1. Replace both with Apple's official "Download on the App Store" badge (from Apple's marketing resources), linked to `https://apps.apple.com/app/id<Apple ID>`.
2. Add `<meta name="apple-itunes-app" content="app-id=<Apple ID>">` to the `<head>` of each page, so Safari on iPhone shows a banner that opens the app.
