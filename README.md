# Cozly website

The public pages of Cozly, served by GitHub Pages at https://and-games-studio.github.io/cozly/
The app was called Couchy until 9 December 2026; the repository and the address were renamed the same day
(the old address, .../couchy/, no longer answers). The `couchy://` links keep the old name: installed apps
only open those.
The app links to them (`PRIVACY_URL`, `TERMS_URL`, `DELETE_URL` and `INVITE_URL` in the app's `AppConfig.kt`).

- `index.html`: home page.
- `privacy/`: privacy policy (Play listing, App Store, the Google and Apple sign-in consent screens).
- `terms/`: terms of use.
- `delete/`: how to delete an account and its data (Google Play's account deletion requirement).
- `join/`: invite links shared from the app (`join/?code=ABCD2345`). On Android it opens the app through an
  intent link, or offers the Play Store when the app isn't installed; elsewhere it shows the code and a
  `couchy://join/CODE` link. The App Store button (Apple ID 6845104160, "Cozly: Watch Together") waits, commented out, until the app is on the App Store.
- `apple/`: Sign in with Apple on Android. Apple's answer comes from the app's `apple-callback` edge function
  in the URL fragment (`#id_token=…&state=…`, never sent to a server) and the page opens
  `couchy://apple-callback` with it. Not linked from anywhere, `noindex`.

Plain HTML and CSS, no build step, no requests to other servers.
