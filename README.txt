Jobsite Calc - how to put it online (GitHub Pages)

1. On github.com make a new repository, e.g. "jobsite-calc" (public).
2. Upload everything in this folder: index.html, sw.js, manifest.webmanifest and the icons folder.
3. Repository Settings > Pages > Deploy from a branch > main > / (root) > Save.
4. After a minute your link is https://YOURNAME.github.io/jobsite-calc/
5. On each iPhone: open that link in Safari > Share > Add to Home Screen.
   On Android: open in Chrome > menu > Install app.

Updating later: replace index.html in the repository with the new one. If the phones don't pick it up,
change VERSION at the top of sw.js (jobsite-calc-v1 -> v2) in the same commit.
