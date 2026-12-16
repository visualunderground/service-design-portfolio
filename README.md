# Service design portfolio

Astro publishes the MDX portfolio to GitHub Pages. Use Node 22.19 or later in the 22.x line. From a clean checkout, run `npm ci`, then `npm run dev`. To validate a release, run `npm run build` followed by `python3 scripts/verify-site.py`. The verifier checks local links, fragments, images and PDFs. Merging to main triggers the Pages workflow.

## Author a case study

See the [case study editorial guide](EDITORIAL.md) for structure, voice, examples and a pre-publication checklist.

Add a file under `content/projects/` and use an existing case study as the frontmatter example. Set a unique `route` and numeric `order`, a title, and relevant tags. The project grid uses that order. Set a subtitle and cover when available. Use `showCover: false` to keep a project thumbnail while omitting the body cover. For project details, supply organisation, stakeholders and a list of contributions together, or omit the block. The route supplies the page heading. Start article sections at `##`.

Keep ordinary text, lists, quotations and headings in Markdown. Use `Challenge` for the design problem, and `Metrics` containing `Metric` for quantified outcomes. For example:

```mdx
<Metrics>
  <Metric value="3" description="research rounds completed" />
</Metrics>
```

Place local images and documents under `public/assets/`, grouped by project. In MDX use paths starting with `/assets/`. Provide meaningful alt text for informative images and empty alt text for decorative images. Use captions for context. Gallery and editorial lightboxes share a full-screen viewer with captions beneath the image and a link to the original.

| Figure purpose | Authoring convention |
|---|---|
| Readable in place | Use `Figure` with `src` and `alt`. |
| Detail benefits from enlargement | Add the boolean `lightbox` prop. |
| Preview of a separate artefact | Set `artefact` with a local file path and a descriptive View label. The figure gets one link. |

```mdx
<Figure
  src="/assets/projects/improving-dvsas-sign-in-experience/password-wireflows-as-is.png"
  alt="Original password wireflows"
  artefact={{
    src: "/assets/projects/improving-dvsas-sign-in-experience/password-wireflows-1.pdf",
    label: "View original password wireflows (PDF)"
  }}
/>
```

In editorial MDX, set `placement` on `Figure` to control its width. The default is `prose`. Placement works independently of `lightbox` and `artefact`, and images keep their original proportions.

| Placement | Layout |
|---|---|
| `inset` | Centred, up to 480px. |
| `prose` | Aligned to the editorial measure, up to 760px on compact layouts or 800px on desktop. |
| `wide` | Aligned to the outer container, up to 1080px. |
| `bleed` | Full viewport width, with the caption kept within the editorial measure and page gutters. Use on a standalone figure. |

For a side-by-side comparison, use the existing `Columns` and put one `Figure` in each `Column`. The pair uses the outer container width with two equal, top-aligned columns and a 24px gap. It stacks below 640px. Leave each figure at the default placement and give it its own caption and `lightbox` setting.

Run `npm run dev` and open `/editorial-media-preview/` to review the placements and figure pair with existing portfolio imagery. The route is available in the development server.

The résumé is intentionally unpublished. The route allowlist is in `src/pages/[...slug].astro`.

## Author a Photos entry

Both `/photos/` and `/behind-the-scenes/` show the same contact sheet. Add an MDX entry under `content/behind-the-scenes/` with a `caption`, a numeric `order` and a `Figure` using a local image. An empty caption falls back to the entry title.

Photos keep their original proportions in equal-height rows with 3px gutters. Rows aim for 200px on desktop, and a partial final row stays left-aligned. Below 28rem (448px at the default font size), each row holds one full-width photo. Justified rows hold at most two photos from 28rem up to 40rem (640px) and at most three from 40rem up to 60rem (960px). At 60rem and above, the available width determines the row size.

Captions appear on hover or keyboard focus. Press Escape to dismiss a caption. Open a thumbnail by clicking, tapping or pressing Enter to see the image and its caption in the full-screen viewer. Previous and Next, or the left and right arrow keys, move through the ordered gallery and wrap at either end. The original image link opens in a new tab. Close or Escape returns focus to the thumbnail that opened the dialog.

For an animated GIF, put a full-frame still alongside it with `.png` appended to the filename, for example `demo.gif.png` beside `demo.gif`. The gallery uses the still in the contact sheet and dialog when the reader prefers reduced motion.

## Design system

[Portfolio in Figma](https://www.figma.com/design/ax6hEJbT2EYMipzvqNcECp/Potfolio) holds References, Foundations and Components, followed by design history. The published site is the appearance and behaviour baseline.

Figma colour roles use slashes. CSS custom properties use the equivalent hyphenated name, such as `surface/header` and `--surface-header`. Keep shared colours and responsive rules in `src/styles/portfolio.css`. Poppins supplies headings, labels and controls. Literata supplies editorial body text. The outer container caps at 1080px and editorial measure at 760px or 800px. CSS handles the intermediate widths between Figma specimens.

| Author or reader sees | Implementation |
|---|---|
| Project grid and cards | `ProjectGrid` maps to Projects.astro |
| Design problem and quotation | `Challenge` maps to DesignProblem.astro. Markdown quotations render as blockquotes. |
| Quantified outcomes | Metrics.astro and Metric.astro |
| Figure, lightbox, View link and video | PortfolioMedia.astro, ImageLightbox.astro, Attachment.astro and Video.astro |
| Grouped columns and principles | Columns.astro, with Column and Principle mapped by the route |
| Article hero and metadata | CaseStudyHero.astro and ProjectDetails.astro |
| Site header and footer | Route shell and SiteFooter.astro |

Check representative home, article, About and Photos layouts at 320px and either side of 640px, 800px and 960px. Check keyboard focus, forced colours, the skip link, mobile menu Escape, dialog focus return and PDF destinations. Editorial rule refinements and hero texture are backlog items.
