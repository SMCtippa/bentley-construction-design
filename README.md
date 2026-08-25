# Bentley Construction and Design

Static marketing site for Bentley Construction and Design (Columbus, OH). Plain HTML/CSS/JS, no build step.

## Local preview

```bash
python3 -m http.server 8949
```

Then open http://localhost:8949

## Contact info

Phone `(614) 440-4781` confirmed by Kyle — wired into the header CTA, hero call button, contact
section, and footer. Location confirmed as Columbus, OH (Upper Arlington area, ZIP 43220) via
directory listings (HomeAdvisor, Yahoo Local, Yelp). **No email is confirmed on file yet** —
confirm on the call and add an `mailto:` link to the contact section if they want one listed.

The Instagram handle `@bentleyconstructiondesign` is public and linked in the header/contact/footer.

**Their existing domain, `bentleyconstructionanddesign.com`, does not resolve (DNS failure as of
2026-08-25)** — worth leading with on the call, since it means their current web presence is
effectively dead even though the business is active and listed on HomeAdvisor/Yelp/Instagram.

## Services

The full services list (Kyle-supplied, likely pulled from a directory listing) was consolidated
from ~25 overlapping/duplicate line items down to 8 categories for the site: kitchen remodels,
bathroom remodels, basement remodels, whole-home renovations, decks & patios, flooring & drywall,
interior/exterior painting, and exterior remodels & roofing. Nothing was dropped — items were just
grouped (e.g. "tile work installation" and "tile work replacement" both fold into bathroom
remodels; "roof installation" and "exterior structural repairs" fold into exterior remodels).

## Hours

Kyle-supplied: Monday–Saturday 6 AM–5 PM, Sunday closed. Shown in the contact section, collapsed
to a single Mon–Sat row since all six days share the same hours.

## Logo

`assets/logo.jpg` is the real logo — a black line-art skyline mark in a circle. Kyle pasted it in
chat; it turned out he'd already saved it to `~/Downloads/375820289_314985551199070_4410273644510080676_n.jpg`
(an Instagram-CDN-style filename, likely pulled from the @bentleyconstructiondesign profile), so it
was copied in directly rather than recreated. It's a flattened JPG with a white background (no
transparency), used as-is for the header, footer, and favicon (`<link rel="icon" type="image/jpeg">`).
If a transparent/vector original ever turns up, swap it in and drop the favicon `type` back to
`image/svg+xml` if applicable.

## Brand colors

No real brand colors are on file (the only asset seen was a monochrome line-art logo), so the site
uses a deep teal accent (`#1f6f78`) — distinct from every sibling prospect site's accent color —
paired with charcoal/graphite, fitting a modern design-build firm. Swap the `--brand` custom
properties in `styles.css` if real brand colors turn up later.

## Contact form

The consultation request form posts to Formspree. Before it will actually send email, replace
`YOUR_FORM_ID` in the form's `action` attribute in `index.html` with a real Formspree form ID
(sign up free at https://formspree.io) — you'll need an inbox to receive submissions, even a free
Gmail created just for this works.

## Deploy

Static site — deploys to Vercel, Netlify, or GitHub Pages with zero configuration.
