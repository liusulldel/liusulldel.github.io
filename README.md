# Shuo Li Liu — academic website

Shuo Li Liu’s [academic homepage on GitHub Pages](https://liusulldel.github.io/).

Research focus: **decision theory: knightian uncertainty, Preference alignment, stochastic choice, Foundations for agentic risk and insurance**.

The site contains source-linked research records with abstracts or clearly labeled summaries. The CV is not published on either host; the About section says it is available by email.

## GitHub Pages

Repository: `liusulldel.github.io`. Publish the root of the default branch through Settings → Pages → Deploy from a branch.

No build step is required. `index.html`, `site.css`, `site.js`, and `.nojekyll` are served directly. `publications.json` retains the displayed research metadata for future updates.

All paper abstracts and publications remain attributable to their respective authors and linked sources. No publication status should be inferred beyond the labels displayed on the site.

## Updating the two homepages

| Change | Files to edit |
| --- | --- |
| Homepage text, navigation, or link placement | `index.html` |
| A paper title, author, status, link, or abstract | The paper’s entry in `index.html` and its matching record in `publications.json`. The homepage displays the HTML directly. |
| Research programme text or a paper download | `agentic-risk-insurance.html` and the relevant PDF. Update the download links wherever the filename changes. |
| CV | Not published. Keep CV files off both hosts and out of this public repository. |
| Layout or interaction | `site.css` for shared styles, `agentic-risk.css` for programme styles, and `site.js` for the publication filters and search. |

The agentic risk programme is linked from its paper in the Research list. To update both sites, commit the changed public files to [the GitHub Pages repository on `main`](https://github.com/liusulldel/liusulldel.github.io/tree/main). Sign in to the [Princeton hosting dashboard](https://cpanel.princeton.edu/dashboard/) with your NetID, open File Manager, and upload the same changed public files to `public_html/`. For a homepage wording or link change, the only web file to upload is `index.html`.

After publishing, open the [GitHub homepage](https://liusulldel.github.io/) and the [Princeton homepage](https://sl6928.mycpanel.princeton.edu/) and follow the changed links. Keep the homepage canonical link pointing to `/` on both hosts and preserve each host’s sitemap, robots file, and Google verification files.

## Homepage design

A typography-led homepage featuring three compact research formulations with expandable scope notes, followed by the 13 research records, topic filters, search, and abstracts. Main formulas are native HTML and remain readable without JavaScript or a math CDN. Existing abstract mathematics uses MathJax.

ADM is stated as an ordinal linear-representation result under exact translated-band demand. The Savage display states unavoidable dominance violation under the full-domain, real-interval and stated set-theoretic assumptions; the QEU display is shorthand for the strictly quasiconcave representation described in its scope note. ADM and QEU are labeled working research.

## Princeton mirror

The [Princeton mirror](https://sl6928.mycpanel.princeton.edu/) serves the same homepage, research page, and assets. Each host has its own `robots.txt` and `sitemap.xml`. The Princeton sitemap lists both its homepage and `agentic-risk-insurance.html`. When syncing the public files to cPanel, preserve its sitemap, robots file, existing subdirectories, and server configuration.

The compact revision emphasizes decision theory, stochastic choice, and expected utility, links the official Princeton Economics graduate directory, and retains only the 2025 regret-theory paper from the regret series.

The result headlines use native MathML for proper subscripts, quantifiers, preference relations, and an argmax representation. Definitions and maintained domain assumptions appear in the accompanying captions and scope notes.

The name appears as an 18px masthead. ADM uses the manuscript’s asset-indexed demand correspondence, written Dₙ, with primes marking the improved payoff environment. The Savage headline displays P1–P6 implying existence of a dominance violation; its scope note states the full-domain assumptions and V=L for uncountable state spaces.

The layout takes visual direction from Plain (https://plain-template.framer.website/), implemented with original static HTML/CSS. A warm neutral background, one sans-serif text family, native mathematics, and a shared left-label/right-content grid establish the hierarchy. Paper titles and years remain visible; coauthors appear for collaborative work. Scope notes, status, links, and abstracts expand through Details. Full English axiom names wrap naturally.

## Agentic risk and insurance research

The [research page](agentic-risk-insurance.html) introduces the v12 AI insurance research draft, its conditional theoretical results, and clearly labeled numerical illustrations. The PDF is a research draft dated 1 November 2026. The page makes no empirical pricing, regulatory-capital, or peer-reviewed-publication claim.
