# awesomeapps.fun

The site at <https://awesomeapps.fun>, served by GitHub Pages from this repository (`CNAME`).

The old site with every app, its updates and its feed is gone (30.11.2026); it is in the Git history before commit 4794e3a. The apps now live at <https://nightshare.awesomeapps.fun>.

## Pages

- `/` is the About-me page: `index.html` with `_layouts/about.html`. The photo is `assets/florian.webp`. The phone number and the street stay off this page: the Impressum carries the address, the page carries only the e-mail. "Apps" in its header links to Nightshare.
- `/ueber-mich/` is the old address of that page. It sends the visitor on to `/`.
- `/caldial/datenschutz/` and `/caldial/privacy/`: the privacy policy of CalDial. They use `_layouts/default.html`, which has no chrome but the Impressum link the law asks for.
- `/impressum/`.
- Every other address shows `404.html`, with links to `/` and to Nightshare.

The fonts are Big Shoulders Display and Newsreader (SIL Open Font License, `assets/fonts/OFL.txt`), served from this site. Loading them from Google Fonts would hand every visitor's IP address to Google.

## Publishing and preview

GitHub Pages builds the site with Jekyll on every push to `main`. There is no build of its own.

For a local preview (Ruby required): `bundle install`, then `bundle exec jekyll serve`. The `Gemfile` is only for that.
