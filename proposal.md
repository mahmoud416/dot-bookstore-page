# Dot Bookstore: Website Overhaul Proposal

Author: Mahmoud Mohamed Samy · Group 1 · 1 January 2027

## 1. Today’s site

The old site is a set of pages that are edited by hand. The book list is out of date, it is slow on phones, and customers cannot order or ask to be notified. My own GitHub Pages page is a first step: it has a header, a footer and a mobile viewport, but no content yet.

Three problems from my audit:

- The page has no meta description, so search results have no summary written by us.
- The browser asks for `favicon.ico`, gets a 404 and logs an error in the console.
- `style.css` blocks the first render, so the page waits for it before showing anything.

## 2. Lighthouse audit

Mobile run on my live page.

| Category | Score | Top finding | Fix |
|---|---|---|---|
| Performance | 100 | Render-blocking request: `style.css` (LCP 0.8 s) | Inline the small CSS in `<head>` |
| Accessibility | 100 | No failed audits | Keep it: add alt text to every new book cover |
| Best Practices | 96 | Console error: 404 for `/favicon.ico` | Add a favicon and link it in `<head>` |
| SEO | 90 | No meta description (`<head>` in `index.html`) | Add `<meta name="description">` |

![Lighthouse scores](images/lighthouse-before.png)

## 3. Goals

- Performance 90+ and LCP under 2.5 s on Mobile.
- Accessibility, Best Practices and SEO 95+ on the home and catalogue pages.
- A visitor can send the “Notify me” form in under 1 minute, and every valid request is saved.

## 4. Proposed site

| Page or feature | Type | Why |
|---|---|---|
| Home and About | Static | The content rarely changes, so it is fast and cheap to host. |
| Catalogue with search | Full-stack | Books and stock change often and should come from a database. |
| Notify me form | Full-stack | Leads must be saved privately. |
| Sales page | Full-stack, login | Only the sales team can see and update leads. |

## 5. Tools

- HTML, CSS and JavaScript for the front end.
- Node.js with Express for the API.
- PostgreSQL for books and leads.
- GitHub Pages for the static pages. The API and database need another host, because GitHub Pages only serves static files.

## 6. Plan

1. **Phase 1:** new Home and About pages that work well on phones, with optimised images.
2. **Phase 2:** database, API and searchable catalogue.
3. **Phase 3:** Notify me form and the sales page.

## 7. How we work

Each task gets its own branch from an up-to-date `main`. The developer opens a pull request, and another developer reviews it. The author fixes the comments on the same branch and merges after approval. Nobody pushes straight to `main`.

## 8. Risks

- **Wrong stock information:** keep one database as the only source and give staff an easy way to update it.
- **Leaked customer data:** use HTTPS, require login for sales and collect only name, email and book.

## Part A answers

**1. Static or full-stack?** A static site fits the About page, because it is mostly text that rarely changes. The catalogue needs a full-stack app, since books and stock change and customers want to search them. The Notify me form also needs an API and a database, because the details must be saved and seen only by sales. So I would mix both: static where we can, full-stack where we need data.

**2. Three most important problems on the old site.** The 2.4 MB hero photo makes the largest content take 7.8 s, which hurts phone users, so I would resize it and convert it to WebP. Loading over http:// puts every visitor at risk of having data read or changed, so I would turn on HTTPS and redirect http to it. Light grey text and covers with no alt text hurt people with low vision or screen readers, so I would darken the text and describe each cover.

**3. Plan and teamwork.** First we build the static pages, because they are quick and fix the phone problems early. Second comes the catalogue with its database, and third the Notify me form, because it depends on the books being in the database. Each developer works on a separate branch and opens a pull request into `main`. Another developer reviews it before merging, and everyone pulls the latest `main` often so no work gets lost.
