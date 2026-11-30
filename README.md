# Hargreaves Utility Group website

The group website for Hargreaves Utility Group, parent company of SES Utilities, Derbyshire Fire & Safety and Coastline Safety Services. It replaces the WordPress site at hargreavesutilitygroup.co.uk.

Built with [Eleventy](https://www.11ty.dev/) from the group design system in this repository (`design-system/`): the same components and class names as the three company sites, with the group's colours, a black header to suit the group logo, and a one-page layout.

- Preview (GitHub Pages): https://brassmonkeyman.github.io/hargreaves-group/
- Live site: https://hargreavesutilitygroup.co.uk/ (not connected yet: see "Going live")

## How changes are made

Nothing goes straight to `main`: branch, pull request, review (with a Netlify deploy preview linked on the pull request; previews need a Netlify sign-in), then merge. Merging runs **Build and deploy**, which publishes to GitHub Pages and, once connected, to the live server.

## Where things are

| File | What it is |
| --- | --- |
| `src/index.html` | The one-page site: hero, About the Group, Our Companies, Contact (with the enquiry form) |
| `src/privacy-policy.html` | Privacy policy (footer and form link to it) |
| `src/_includes/layouts/base.njk` | Shared layout: head, header and menu, footer. The accreditations row and group line only show when set in `site.json` |
| `src/_data/site.json` | Name, phone, email, address, logo, menu items |
| `src/styles.css` | All styling. Group colours at the top; the dark header and company-card styles at the end |
| `src/images/` | Header logo (built from the group logo's emblem and wordmark), the full group logo, and the three company logos (copied from their sites) |
| `design-system/` | **Design system for all four group sites**: brand book, each site's colours and differences, design tokens, component styles and previews. Not published; open `design-system/index.html` to browse it |
| `src/contact.php`, `src/form.js` | Enquiry form; `contact.php` emails info@hargreavesutilitygroup.co.uk (needs PHP on the server) |

### Colours (from the group logo)

| Variable | Value | Use |
| --- | --- | --- |
| `--brand` / `--brand-dark` | #0058b8 | Wordmark blue: links, buttons, card edges (6.8:1 on white) |
| `--brand-light` | #f86808 | Fire orange: main button on dark grounds, with navy text (5.5:1) |
| `--on-dark-accent` | #70c8f8 | Lightning blue: active menu item on the black header |
| `--brand-deep` | #0a2a55 | Blue end of the hero gradient (from black) |
| `--charcoal` | #0f1f33 | Deep navy headings and the dark band |

## Previewing on your computer (optional)

`npm install`, then `npm start`. On Windows, run `npm prune` before committing `package-lock.json`.

## Going live on hargreavesutilitygroup.co.uk

Add the `FTP_SERVER`, `FTP_USERNAME` and `FTP_PASSWORD` secrets for the hargreavesutilitygroup.co.uk hosting (see `docs/deploy.md`), do a dry run, then deploy. **The first real deploy replaces the WordPress site's homepage.**

## Still to confirm

- The group email info@hargreavesutilitygroup.co.uk is used for the contact details and the enquiry form.
- The privacy policy is the same plain-English wording as the SES site. Have it checked before going live.
