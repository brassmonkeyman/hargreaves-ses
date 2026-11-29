# SES Utilities website

Website for SES Utilities: fire hydrant testing, underground leak detection, lightning conductor testing, thermal imaging and drawing office services for industrial, commercial, educational and healthcare premises. A Hargreaves Utility Group company.

Built with [Eleventy](https://www.11ty.dev/) from the Coastline Safety Services design system (in the `hargreaves-coastline` repository, `design-system/`): the same layout, components and class names, with SES colours and content.

- Preview (GitHub Pages): https://brassmonkeyman.github.io/hargreaves-ses/
- Live site: https://sesutilities.co.uk/ (not connected yet: see "Going live" below)

## How changes are made

Nothing goes straight to `main`. Every change follows the same steps:

1. The change is made on its own branch.
2. The branch is pushed and a **pull request** is opened against `main`.
3. You review the pull request on GitHub and tick the checklist.
4. You press **Merge**. The **Build and deploy** workflow builds the site and publishes it to GitHub Pages (and, once connected, to the live server) within a minute or two.

To reject a change, close the pull request without merging.

## Where things are

| File | What it is |
| --- | --- |
| `src/_includes/layouts/base.njk` | **Shared layout**: page head, header and menu, footer, scripts |
| `src/_data/site.json` | **Shared details**: company name, phone, email, address, logo, menu items, accreditation logos, group line |
| `src/index.html` | Home page |
| `src/fire-hydrant-testing.html` | Fire hydrant testing, signage and remedial works |
| `src/underground-leak-detection.html` | Underground leak detection and gas leakage surveys |
| `src/lightning-conductor-testing.html` | Lightning conductor and earth electrode testing |
| `src/thermal-imaging.html` | Thermographic inspection |
| `src/drawing-office.html` | Drawing office, CAD and utility mapping |
| `src/about-contact.html` | About and contact, with the enquiry form |
| `src/privacy-policy.html` | Privacy policy (linked from the footer and the form) |
| `src/styles.css` | All styling. The colours are at the top; everything else matches the design system |
| `src/menu.js` | Phone and tablet menu (hamburger button, up to 1060px wide) |
| `src/form.js`, `src/contact.php` | Contact form: sends without leaving the page; `contact.php` emails enquiries to info@sesutilities.co.uk (needs PHP on the server) |
| `src/images/` | Logo, photos, accreditation logos and the group emblem |
| `src/favicon.ico`, `src/icon-*.png`, `src/apple-touch-icon.png` | Browser tab and home-screen icons |

### Colours

SES red, with the group's charcoal for text. Set once at the top of `src/styles.css`:

| Variable | Value | Use |
| --- | --- | --- |
| `--brand` | #ff030e | SES red from the logo. Accents only: card edges, ticks, underlines |
| `--brand-dark` | #c00d17 | Links and buttons (6.3:1 on white) |
| `--brand-deep` | #8e0b12 | The dark end of the home banner |
| `--brand-light` | #ffc7c4 | Buttons and focus rings on dark grounds |
| `--charcoal` | #494f58 | Headings, menu, dark bands (shared with the group) |

The logo is the blue "SES UTILITIES" badge from the Hargreaves Utility Group logo, kept blue.

## Previewing on your computer (optional)

Needs [Node.js](https://nodejs.org/). In this folder run `npm install`, then `npm start`, and open the address it prints. If you install or update packages on Windows, run `npm prune` before committing `package-lock.json`.

## Going live on sesutilities.co.uk

The workflow already contains the FTP upload to a live server, but it does nothing until the server details are added. See `docs/deploy.md`: add the `FTP_SERVER`, `FTP_USERNAME` and `FTP_PASSWORD` secrets for the sesutilities.co.uk hosting, do a dry run, then deploy. **The first real deploy replaces the current sesutilities.co.uk homepage.**

## Still to confirm

- The old site's service pages gave **01332 498138** as the number to call; this site uses the SES office number **0121 751 3103** throughout.
- The privacy policy has been updated from the old Data Protection Act 1998 wording to current UK law, in plain terms. Have it checked before going live.
- Accreditation logos (CSCS, EUSR, IHEEM, SafeContractor) are shown as on the old site; confirm SES holds each.
