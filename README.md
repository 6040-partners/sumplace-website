# Sumplace website

The public website for Sumplace, at <https://getsumplace.com>. It is one static page plus a "page not found" page. There is no build step and nothing to install.

This repo is public. Anything committed here can be read by anyone, including past versions.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site: text, styles, script and the product pictures, which are drawn in HTML |
| `404.html` | Shown when a page does not exist |
| `og-image.png` | Picture shown when the link is shared |
| `favicon.*`, `icon-*.png`, `apple-touch-icon.png` | Site icons |
| `robots.txt`, `sitemap.xml` | Files for search engines |
| `CNAME` | Tells GitHub Pages to use `getsumplace.com`. Removing it can take the site off that address |

## Editing

Edit `index.html` directly. The price appears more than once in it, so search for the old figure and change every copy.

To check a change on your own computer, run this in the repo folder and open <http://localhost:8080>:

```sh
python3 -m http.server 8080
```

The form does not send anything to a server. It opens the visitor's email app with a message to `hello@getsumplace.com`, and the visitor has to press send.

Fonts load from Google Fonts, so they need an internet connection.

## Publishing

GitHub Pages publishes the `main` branch, from the top folder. A change merged or pushed to `main` goes live without a further step. There are no automated checks before it does.
