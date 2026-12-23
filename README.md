# Game Hub: privacy policy and support pages

The two public pages App Store Connect asks for. This repo holds **only these pages**, never the app's code.

- `index.html` is the Support URL.
- `privacy.html` is the Privacy Policy URL. The app's Settings → About opens both.

Meant to be live at https://nahidptr.github.io/gamehub-pages/ (Pages deploys `main` from the root). Edit, commit
and push; Pages redeploys in about a minute.

## Publishing it (once)

1. Create an empty **public** repo named `gamehub-pages` on github.com. Pages needs public on a free account.
2. Push this folder:
   ```bash
   git remote add origin https://github.com/nahidptr/gamehub-pages.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root**.
4. Turn **Issues** on (repo Settings → General → Features). The support page sends questions there.
5. Check both pages open:
   - Support URL: https://nahidptr.github.io/gamehub-pages/
   - Privacy Policy URL: https://nahidptr.github.io/gamehub-pages/privacy.html

The app has these URLs built in (`AppPages` in `HubSettingsView.swift`), so keep the repo name.
