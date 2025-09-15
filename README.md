### Production-ready redirect page (copy & deploy)
# Save this as index.html on your go.yourdomain.com or similar. #


## How it works

The script checks device type via navigator.userAgent and tries to open the app URI for mobile apps.

If that fails (app not installed), it sends the user to the appropriate store.

Buttons are shown as a fallback so desktop users or browsers that block redirects can still click.


## Modern and robust: Firebase Dynamic Links (recommended free option)

If you want deeper features (deferred deep linking, analytics), use Firebase Dynamic Links:

Create a Dynamic Link domain (yourapp.page.link).

Configure iOS App Store ID and Android package in Firebase console.

Generate a short dynamic link (e.g., https://yourapp.page.link/xyz) that opens app if installed or routes to the store if not.

Firebase handles all user-agents and deferred deep links for you, and records click analytics.
# Why Firebase: free tier is generous, integrates with Google Analytics, and supports deferred deep links (open specific screen after install). #


## Universal links / App Links (best UX if you own the domain)

Configure Apple Universal Links (apple-app-site-association file on your domain) so iOS opens app directly when the user clicks your domain link.

Configure Android App Links with assetlinks.json.

These require some setup but give native behavior (avoids the App Store redirect dance).


## Best practices

Always use HTTPS and an SSL-protected one-link domain.

Provide a fallback landing page with clear store badges and manual buttons.

Add UTM/track params so you can track installs & campaigns.

Test across many devices/browsers (Safari iOS, Chrome Android, desktop).

If you need deep links (open a specific screen), plan the app-side handling and include parameters in the redirect URL.
