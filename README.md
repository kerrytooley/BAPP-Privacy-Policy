# BAPP-Privacy-Policy

Static privacy policy site for BAPP. No dependencies or build step are required.

This repository is the source of truth for BAPP's privacy policy. The homepage
(`index.html`) is the policy itself: edit it here when the policy changes. The
BAPP app links to the published page. The older copy in the BAPP repository
(`privacy-policy.html/`) is out of date and is being removed; don't edit it.

## Publish on GitHub Pages

After merging to `main`:

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose the **main** branch and **/ (root)** folder, then **Save**.

Once GitHub Pages finishes deploying, the policy will be available at:
https://kerrytooley.github.io/BAPP-Privacy-Policy/

Use that URL in App Store Connect and Google Play Console.

## Preview locally

Open `index.html` directly in a browser, or serve the repository with Python:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000/. There is no existing automated test suite.
