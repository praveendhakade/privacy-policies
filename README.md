# Android Game Privacy Policies

This repository hosts privacy policy pages for Android games. Each game has its own folder containing its policy as a standalone HTML page.

## Policies

- [Hullbreaker: Boss Rush](./hullbreaker-boss-rush/Privacy-Policy.html)

## Adding a policy

1. Create a folder for the game, using a clear, URL-friendly name.
2. Add the policy as `Privacy-Policy.html` in that folder.
3. Keep the page self-contained so it can be served as a static file.
4. Add a link to the new policy in the list above.

Keep each policy accurate to the game's actual data practices, permissions, SDKs, and sharing features. Update its effective date whenever the policy changes.

## Hosting

The pages are static HTML and can be served by a static hosting provider. This repository includes a GitHub Actions workflow that publishes each `*/Privacy-Policy.html` file to GitHub Pages when changes are pushed to `main`. You can also run it manually from the repository's Actions tab and choose a policy folder; after deployment, the selected policy URL appears in the run summary and as the `policy_url` job output. All policy pages remain deployed regardless of the selection.

To enable deployment, set the repository's Pages source to **GitHub Actions** in **Settings → Pages**. When adding a game, add its folder name to the workflow's `app` input choices. After a successful deployment, use the public URL for the relevant policy page wherever the game or its store listing requests a privacy policy URL.
