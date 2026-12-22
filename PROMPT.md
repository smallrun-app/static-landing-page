# How this app was made

An agent wrote this app from the prompt below: Claude Opus 5.6, in Claude Code, on 22 December 2026. Copy the prompt to your own agent, change what you like, and let it build and deploy your version.

## Prompt

```text
Build a landing page for a small neighbourhood bakery as a static site, ready to deploy on SmallRun. First read https://www.smallrun.app/AGENTS.md and follow its rules.

- The bakery is made up: "Corner Crumb". Give it a short introduction, a menu with prices, opening hours, a map-free "How to find us", and answers to 4 common questions. Use a made-up address, and an email address and a phone number that cannot belong to anyone.
- Plain HTML and CSS, in one index.html, one stylesheet and a 404.html. No JavaScript, no build step, no framework, no CDN, no web fonts, and no request to another site.
- Draw the pictures as inline SVG, so that there is no photo to license.
- Make it warm and distinctive, not a generic template. It works from a 320 px phone to a wide screen, in light and dark mode, and when printed.
- Make it accessible: headings in order, enough contrast in both modes, visible focus, a skip link.
- Add a title, a description, Open Graph tags and an SVG icon.
- Write a short README.md: what the page is, how to look at it locally, and what to change to make it your own.

Keep the code small and easy to read. Check the page in a browser at a phone and a desktop width before you finish. Do not deploy it.
```

## What was added to the prompt

The agent was also told to work in an empty folder, to write in English, to do no more than the prompt says, and to leave no build output behind. It was told to keep its screenshots out of the project.

Not written by the agent: this file, `.smallrunignore` (it keeps these texts off the site), `LICENSE`, `AGENTS.md` (a copy of https://www.smallrun.app/AGENTS.md), and in `README.md` the button and the section "Deploy your own copy". The code is as the agent left it.
