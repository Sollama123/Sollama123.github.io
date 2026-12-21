# Sollama123.github.io

The account's GitHub Pages root. It holds one small page that forwards
`https://sollama123.github.io/` to the ClearMic site at
<https://sollama123.github.io/ClearMic/>, which is built and deployed from the
[ClearMic](https://github.com/Sollama123/ClearMic) repository's `site/` folder.

No content lives here: the page only forwards (meta refresh and `location.replace`,
keeping the `#section` hash) and offers a plain link for anyone who does not follow it.
`404.html` is the same page so unknown root paths land on the site too.

The same page is also at `404.html`. If the site is ever renamed, update the three URLs
in both files (`refresh`, `canonical` and the link/`location.replace`).
