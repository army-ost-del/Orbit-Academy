# Orbit Academy — 36 Months

A decision game about flipping, short-term rentals, and rental property. Run a
three-year investing career and find out what the spreadsheet doesn't tell you.

Built by Orbit Real Estate, LLC — Lehigh Valley, Pennsylvania.

---

## What's in here

| File | What it is |
|---|---|
| `index.html` | The entire game. Self-contained — all HTML, CSS, and JavaScript in one file. |
| `favicon.png` | Browser tab icon (the Orbit logo). |
| `apple-touch-icon.png` | Home-screen icon when someone saves the game to an iPhone or iPad. |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is instead of running them through Jekyll. Empty on purpose — don't delete it. |
| `README.md` | This file. |

The only outside thing the game loads is Google Fonts. It needs an internet
connection for the type to look right, but the game itself runs fine without it.

---

## Putting it on GitHub Pages

### The quick way (no command line)

1. Go to <https://github.com/new> and create a repository. Name it something
   like `orbit-academy`. Set it to **Public** — GitHub Pages only works on
   private repos with a paid plan. Don't add a README; this folder has one.
2. On the new empty repo page, click **uploading an existing file**.
3. Drag in everything from this folder, including the `.nojekyll` file.
   If your file browser hides it, turn on hidden files:
   - **Windows:** File Explorer → View → check *Hidden items*
   - **Mac:** press `Cmd + Shift + .` in Finder
4. Click **Commit changes**.
5. Go to **Settings → Pages**. Under *Build and deployment*, set **Source** to
   *Deploy from a branch*, pick branch **main** and folder **/ (root)**, then
   **Save**.
6. Wait about a minute, then load:

   ```
   https://YOUR-USERNAME.github.io/orbit-academy/
   ```

### The command line way

```bash
cd path/to/this/folder
git init
git add .
git commit -m "Orbit Academy"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/orbit-academy.git
git push -u origin main
```

Then do step 5 above to switch Pages on.

---

## Updating the game later

Replace `index.html` and push again:

```bash
git add index.html
git commit -m "Update game"
git push
```

Pages redeploys in under a minute. If you don't see the change, it's almost
always your browser cache — hard-refresh with `Ctrl + Shift + R`
(`Cmd + Shift + R` on a Mac).

---

## Using your own domain

1. Add a file named `CNAME` to this folder containing one line and nothing else,
   for example: `play.orbitrealestatellc.com`
2. At your domain registrar, add a CNAME record pointing that subdomain to
   `YOUR-USERNAME.github.io`.
3. In **Settings → Pages**, enter the domain and tick **Enforce HTTPS** once the
   certificate finishes provisioning. That can take up to a day.

---

## Things worth knowing

- **The repo has to be public** for free GitHub Pages hosting. Anyone can read
  the source of `index.html`, so don't put anything private in it.
- **`index.html` is the required filename.** Pages looks for it by name at the
  root. Renaming it gives you a 404.
- **No license file is included**, which under copyright law means all rights
  reserved. That's probably what you want for now. If you'd rather let people
  copy or build on it, add a `LICENSE` file — GitHub will suggest one when you
  click *Add file → Create new file* and name it `LICENSE`.
- **Sharing previews:** if you want a proper title card when the link gets posted
  to Facebook, iMessage, or LinkedIn, add Open Graph tags inside `<head>`. You
  need the final URL first, so it's easier to do after the site is live.
