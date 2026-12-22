# Sollama123.github.io

The account's GitHub Pages root. It holds one small page that forwards
`https://sollama123.github.io/` to the AutoFrame site at
<https://macforgehq.github.io/autoframe/>, which is built and deployed from the
[AutoFrame](https://github.com/macforgehq/autoframe) repository's `site/` folder.

No content lives here: the page only forwards (meta refresh and `location.replace`,
keeping the `#section` hash) and offers a plain link for anyone who does not follow it.
`404.html` is the same page so unknown root paths land on the site too. Both are styled
with AutoFrame's palette (light and dark), logo mark and gradient headline.

GitHub Pages serves this repository from `main` (branch build, root folder); pushing a
change to `index.html` / `404.html` republishes the root.

The apps and their sites now live in the MacForge org: FocusLock AI at
<https://macforgehq.github.io/FocusLockAI/> and ClearMic at
<https://macforgehq.github.io/ClearMic/>.

If the AutoFrame site is ever renamed, update the three URLs in both HTML files
(`refresh`, `canonical` and the link/`location.replace`).
