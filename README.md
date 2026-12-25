# 1000+ English Phrasal Verbs: website

The website of the iOS app **1000+ English Phrasal Verbs**, served by GitHub Pages:

- Home (the App Store marketing URL): https://vt921102.github.io/phrasal-verb-site/
- Support (the App Store support URL): https://vt921102.github.io/phrasal-verb-site/support.html
- Release notes: https://vt921102.github.io/phrasal-verb-site/releases.html
- Privacy policy: https://vt921102.github.io/phrasal-verb-site/privacy.html

Plain HTML and CSS, with no build step, no external fonts and no scripts, so the site itself tracks nothing either. `home.css` styles the home page; `style.css` styles the support page, the release notes and the privacy policy.

The screenshots in `screens/` are web-sized copies of the English App Store screenshots in the app repo (`AppStore/Screenshots/en-US`).

## Release notes

For each new version of the app, add a card at the top of `releases.html`, with the same changes as "What's New in This Version" in App Store Connect.

## App Store link

The app is on the App Store: https://apps.apple.com/app/id6850118772 (Apple ID `6850118772`). The link has no country in it, so each visitor lands in their own country's store.

- The home page shows Apple's "Download on the App Store" badge in two places, the hero and the closing section, both linked to the store. `app-store-badge.svg` is Apple's official artwork from its marketing resources, kept in this repo so the page loads nothing from other sites. Don't redraw or recolour it.
- Every page has `<meta name="apple-itunes-app" content="app-id=6850118772">` in its `<head>`, so Safari on iPhone shows a banner that opens the app. Add it to any new page.
