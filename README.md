# www.ladja.africa

Group website for Ladja and Partners. Plain static HTML, CSS and a few lines of JavaScript: no build step, no dependencies. Everything at the root of `main` is the site.

## Structure

```
index.html            Home page
404.html              Not-found page
assets/css/site.css   All styles
assets/js/site.js     Scroll reveals and footer year
assets/fonts/         Fira Sans family (SIL Open Font Licence)
assets/img/           Logos, the Fold, photography
CNAME                 Custom domain for GitHub Pages
```

## Photography

All photography is in `assets/img/`: `hero.jpg`, `frame.jpg` (cut to the Fold shape in About), `steel.jpg`, `cotton.jpg`, `retail.jpg`, plus `og.png` for link previews. To replace one, keep the file name, export as JPEG at quality 80 and keep it under 400 KB. If a file is ever missing, its section shows a solid brand colour instead of a broken image.

## Contact details

The contact email is hello@ladja.africa. To show a registered address, add a `<p>` under the email in the contact section of `index.html`.

## Deploying

GitHub Pages: Settings › Pages › Deploy from branch › `main` / root. The `CNAME` file sets the domain. At the DNS host for ladja.africa, point `www` with a CNAME record to `bubbasadiq.github.io`, and turn on Enforce HTTPS once the certificate is issued.

Vercel or Netlify: import the repo with no build command and the root as the output directory, then add `www.ladja.africa` as the domain. The `CNAME` file is ignored there.
