# GT Development

Marketing site for GT Development. It is static HTML, CSS, and JavaScript, with all copy and image paths in `content.json`. There is no build step. The site is served from the repository root and deployed by Netlify to [https://gtdevelopment.us/](https://gtdevelopment.us/).

## Stack

| File | Role |
| --- | --- |
| `index.html` | Page structure, styles, and the script that renders `content.json` |
| `content.json` | Editable text and image paths, including the contact form headline and subheading |
| `thank-you.html` | Page shown after the contact form is submitted. It is marked `noindex`. |
| `images/` | Photos referenced by `content.json` |
| `admin/` | [Decap CMS](https://decapcms.org/) at `/admin` (`admin/index.html` loads the CMS; `admin/config.yml` defines the fields) |
| `favicon.svg` | Site icon |
| `robots.txt`, `sitemap.xml` | Crawler files for the public homepage |

Decap CMS uses Netlify Identity and Git Gateway (`backend: git-gateway` in `admin/config.yml`, publishing to `main`). The Identity widget on the homepage sends a logged-in editor to `/admin/`. Publishing in the CMS commits an updated `content.json`. Netlify then deploys that commit. No build command is required; the publish directory is the repository root.

## Editing content

Change copy or photos in either of these ways. Both write the same file.

1. **Decap CMS.** On the deployed site, open `/admin`, sign in with a Netlify Identity user, open **GT Development Website Content**, edit the form, and publish.
2. **Git.** Edit `content.json` directly. Put new photos in `images/` and point the image fields at those paths. Push to `main`.

The contact block is a Netlify Form named `contact`. Its headline and subheading come from `contact.headline` and `contact.sub` in `content.json` (or the Contact fields in `/admin`). The form itself is static HTML in `index.html` so Netlify can detect it at deploy time. A successful submission opens `/thank-you.html`. There is no public email address on the site.

CMS sections: Hero, Stats, Origin, Who We Are, Discover, The Process, Projects, Where We're Building, Capital Stack, Partners, Who We Serve, FAQ, Contact, and Footer. Project profiles (name, location, status, specs, description, cover, and gallery) are the Projects fields. Where We're Building is the neighborhood photo row.

Layout, colors, section order, and the SEO tags in `index.html` are not in `content.json`. The meta description, canonical URL, Open Graph and Twitter tags, and Organization JSON-LD are in the document head. The postal address in that JSON-LD is separate from `contact.headquarters`. If the headquarters address changes, update both. The JSON-LD block does not include people, figures, or a track record.

## Local preview

`content.json` is loaded with `fetch`, so open the site over HTTP rather than as a file:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080/`.
