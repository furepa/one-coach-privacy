# one-coach-privacy

The published privacy policy for the **One Coach** Android app.

- `index.html` — the policy. Self-contained: no build step, no theme, no
  framework. Edit it and push; that is the whole publishing process.
- `.nojekyll` — serve the file as-is.

## Rules for editing

- **The URL must never change.** It is registered with the app's store listing
  and linked from inside shipped builds. A moved page is a dead link in every
  copy of the app already installed.
- **Update the date at the top whenever the text changes**, and note material
  changes in the app's release notes — the policy itself promises both.
- **Every claim must be true of the shipped app.** Promise the property, not
  the implementation: a claim naming an exact algorithm or folder becomes false
  the day that detail changes, with no test to catch it.
- Translations, if added, go in per-locale directories so the English URL keeps
  working unchanged.
