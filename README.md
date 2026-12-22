# Corner Crumb

[![Deploy to SmallRun](https://www.smallrun.app/deploy-button.svg)](https://console.smallrun.app/deploy?repo=https://github.com/smallrun-app/static-landing-page)

A landing page for a made-up neighbourhood bakery: a short introduction, a menu, opening hours, directions and four common questions. It is plain HTML and CSS, with the pictures drawn as inline SVG. There is no JavaScript, no build step and no request to another site.

| File | What it is |
|---|---|
| `index.html` | The page |
| `style.css` | The styles, for light mode, dark mode and print |
| `404.html` | The page for a missing file |
| `icon.svg` | The icon in the browser tab |

## Deploy your own copy

Click the button at the top, or tell your agent:

> Clone https://github.com/smallrun-app/static-landing-page and deploy it to SmallRun. Follow https://www.smallrun.app/AGENTS.md.

- The copy runs in your own SmallRun account and uses your free trial or one of your app slots.
- A new app is public: anyone can open it. To let in only the people you invite, make it private in the console or with `smallrun visibility private`.
- An agent wrote this app from one prompt: see [PROMPT.md](PROMPT.md).

## Look at it locally

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Use a server and not a double click on the file: the links to the stylesheet and the icon start at the root of the site.

## Make it your own

- **Text:** change the name, menu, prices, hours, directions and answers in `index.html`. The address, phone number and email address are made up, so replace all three, also in the `tel:` and `mailto:` links. Remove the note in the footer.
- **Search and sharing:** change the `<title>`, the description and the `og:` tags at the top of `index.html`. Once you know the site's address, add `og:url`, and `og:image` if you have a picture to share.
- **Colours:** they are at the top of `style.css`, once for light mode and once for dark mode.
- **Pictures:** edit the `<svg>` elements in `index.html`. Their colours are under "Drawings" in `style.css`.

## Deploy

The folder is ready for [SmallRun](https://www.smallrun.app) as it is. It needs no `smallrun.yaml`.
