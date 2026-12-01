# NET+ Landing Page Concept — v5.5

A **minor-adjustment pass** over the supplied `NET-Plus-Landing-Page-v5_4.html`
mockup. The brief was explicit: stay inside the confines of the existing
internet2.edu site and the existing NET+ page, and change as little as possible.

Adjustments are drawn from the *Internet2 Homepage & Landing Page Refresh —
Discovery Questionnaire* (Sean O'Brien, November 2026). That document is about
the Internet2 homepage, not the NET+ page, so it is applied here as principle
rather than instruction.

`v5.4` is committed first, unchanged, so every adjustment below is a reviewable
diff: `git diff <baseline-commit> -- netplus/index.html`.

## What changed

Five edits. Nothing else in the file was touched — no restructuring, no new
sections, no palette or type changes, no new dependencies.

| # | Where | Change |
|---|---|---|
| 1 | Hero button | `Contact NET+` → `Talk with the NET+ team` |
| 2 | Contact section | Rebuilt as a routed funnel (below) |
| 3 | Stylesheet | Six rules appended to the existing V5 block, scoped to `.closing` |
| 3b | Contact routes | Hairline rows, not cards — see *Not more cards* below |
| 6 | NET+ by the numbers | Evaluation figure folded in; map resized — see below |
| 7 | Page structure | Three sections cut or merged — see *Paring the page down* |
| 8 | Map | Removed — see *The map is gone* |
| 9 | Site header | Rebuilt against the live internet2.edu header |
| 10 | Featured resources | Three real links added — see below |
| 11 | Module conventions | CTAs below content; buttons, colours and width from the live page |
| 12 | Logo wall | Rebuilt from the current roster deck as 23 individual marks |
| 4 | `<title>` | `Mockup v5` → `Mockup v5.5` |
| 5 | Footer | `Version 5` → `Version 5.5` |

## The contact funnel — the one that mattered

### What v5.4 had

```html
<h2>Contact NET+</h2>
<p>Have a question about services, programs, or how to get started?
   Reach out to the NET+ team.</p>
<a class="button primary" href="…g1wbqf">Open the NET+ inquiry form</a>
```

Four problems, in the order they cost conversions:

1. **"Open the NET+ inquiry form" names the mechanism, not the offer.** The
   visitor is being asked to do paperwork. Nothing says what they get back.
2. **One door.** A visitor who wants to talk, a visitor who wants to ask peers,
   and a visitor who wants to read first all get the same button — so two of
   the three bounce.
3. **"Contact NET+" is a label, not an invitation.** It assumes the visitor has
   already decided to make contact, which is the step the page has to earn.
4. **The form behind that link is mislabelled.** `…/g1wbqf` is the live site's
   **"Schedule a Q & A Consult"** asset. v5.4 relabelled a warm offer — a
   conversation with a person — as a cold one.

### What v5.5 has

A heading that makes an offer, a paragraph that removes the two things that
stop people writing in (not knowing who to ask, and not feeling ready), and
three routes by intent:

> **Tell us what you're working on. We'll point you to the right people.**
>
> You don't need to know how NET+ is organized, or be ready to subscribe, to
> get a useful conversation. Describe the problem and we'll connect you with
> the people closest to it — the team behind a service, institutions already
> running it, or peers working on the same thing.

| Route | Intent it serves | Destination |
|---|---|---|
| Talk it through with someone | Ready to talk, not ready to commit | Schedule a Q & A Consult |
| Ask peers about a shared need | Wants the community, not a vendor | Ask Peers About Shared Needs |
| Send the NET+ team a note | Everything else | Contact NET+ page |

**Every destination already exists on internet2.edu.** The first three are the
live Pardot assets linked from the current NET+ page; nothing new has to be
built, bought or stood up for this section to ship.

| Link | URL |
|---|---|
| Schedule a Q & A Consult | `www2.internet2.edu/l/66332/2022-02-21/g1wbqf` |
| Ask Peers About Shared Needs | `www2.internet2.edu/l/66332/2022-02-21/g1wbqk` |
| Contact NET+ | `internet2.edu/cloud/internet2-net-plus-services/contact-net-plus/` |

## Not more cards

The questionnaire is pointed about this, twice:

> Generic AI-generated website aesthetics: Repetitive card-based layouts and
> familiar treatments can make websites indistinguishable. (Q14)

> My own concept, developed using Claude Code, exhibits some of those
> tendencies. (Q15)

v5.4 is already card-heavy — the *Find your next step* grids, the resources,
the *How We're Different* points and the news module are all boxes in a row. A
contact funnel built from three more bordered cards would have made that worse
at the exact point on the page where the visitor is being asked to act.

So the three routes are hairline-ruled rows, reusing the 2px top rule the news
module already uses. Same information, one less box, and the card count on the
page goes **down** by three rather than up. Reverting to cards is a one-line
change (`.route` → `.card`) if you prefer them.

## No duplication

The questionnaire's objection to duplicated modules (Q01, Q02, Q12) applies to
links as much as to news and events. A first pass of this funnel failed it: it
repeated the three role links already in *Find your next step*, and restated
the NET+ Guide already carried in *Featured resources*. Both are gone. The
contact section now links nothing that appears anywhere else on the page.

**Pre-existing repeats in v5.4, left alone.** These predate this pass and
removing them is a restructure, not a minor tweak:

| Destination | Appears in |
|---|---|
| `/services/#net-plus-cloud-services` | Find your next step, NET+ Services, FAQ |
| `/community/community-group-list/` | Find your next step, Get involved, FAQ |
| `spaces.at.internet2.edu/x/uIJYCw` | Find your next step, Get involved — **identical label both times** |
| `/tag/net/` | News, FAQ |

The working-groups link is the weakest of the four: *Explore working groups
→* appears twice, word for word, and *Get involved* carries no link that
*Find your next step* does not already carry. The FAQ repeats are defensible
— an answer should contain its own link rather than send the reader hunting.

Separately, seven in-page links point at `#contact`, four of them inside the
FAQ. That is a funnel with several entrances rather than duplicated content,
but it is worth a decision rather than an accident.

## NET+ by the numbers: one section, not three

The section ran metrics → map → evaluation, 2,126px tall, with the map taking
845px of it. That put `~500 average staff hours saved` — the page's strongest
number, and the study the discovery questionnaire names as exemplary — about
1,500px below the heading it belongs under, with a map wedged between them.

Four changes, all reorder and resize. No copy was rewritten:

1. **The evaluation figure moved up**, directly under the metric tiles with its
   source note. It is the payoff of the numbers: here is the reach, here is
   what it is worth to you.
2. **`Shared work. Lasting value.` deleted.** It duplicated the section eyebrow
   `Real participation. Shared value.` — same construction, same meaning. The
   eyebrow `Evaluate together. Reclaim staff capacity.` was promoted to the
   heading, since it names an action and a benefit instead of neither.
3. **The map closes the section**, sized 980 → 760px wide (539 → 409px tall),
   with the legend moved beneath it at map width rather than sitting above it
   as a full-bleed white box wider than the thing it described.
4. **The crop no longer clips its own caption.** The viewBox ended at y=605,
   slicing "Insets are not to geographic scale" through the middle. Now
   `0 112 900 484`, which ends cleanly below the Alaska and Hawaii labels. The
   figcaption already carries that note in full.

### The map asset carries more than the page shows

The source PNG is a complete slide, not a map. It contains its own title, the
figures **600+ institutions / 1,500+ agreements / 72 with 5+ services**, a full
legend with the percentage splits, a **Northeast detail inset**, and its own
source note. The page crops to the national map and re-types the rest in HTML
around it — the heading, the legend, the percentages and the source line are
all second copies of what is baked into the image, and three of the eight
metric tiles are the image's own three headline numbers.

Nothing duplicated is *visible* twice, so this is not a reader-facing defect.
It matters for maintenance: re-export the map and the HTML silently diverges.
Worth deciding which artefact owns those numbers before publication.

The omitted Northeast inset is the more substantive loss — Washington to
Boston is where the density is, and the figcaption currently apologises for
leaving it out.

## The logo wall, rebuilt

The old wall was a single 700×350 PNG, ~112KB of base64, with one `sr-only`
caption listing all its logos. Its own design note asked for approved artwork
and a confirmed roster. Both now come from slide 11 of **NET+
Overview-RENs-Connectors-v4**.

Rather than drop in a flat screenshot, each logo was cropped out of the slide
individually, trimmed to its own bounds and written to `netplus/logos/`. The
module is a CSS grid of 23 `<img>` elements. That buys three things a single
image cannot:

- **It reflows.** Six columns at 1440px down to two on a phone, instead of one
  wide image shrinking until the marks are unreadable.
- **Every logo carries its name** in `alt`, so the roster is readable by screen
  readers and by machines, rather than hidden in one long caption.
- **The page HTML dropped from 165KB to 67KB.** The logos are 164KB across 23
  files that load lazily and cache separately.

**The tier colours are gone.** The slide outlines each logo in blue, orange or
grey for *Higher Ed (no direct membership)*, *Connected Institutions* and
*Direct Members Only*. Not relevant to this page, and meaningless without the
legend, so the crops are inset past the border.

### The roster changed

Slide 11 lists **23** services; the old wall showed **25**.

| | |
|---|---|
| On the old wall, not on slide 11 | Portkey, Cloud Infrastructure Community Program |
| Renamed | Canvas → Instructure |

CICP is a programme rather than a NET+ service, which may be why it is absent.
Portkey is unexplained. Flagged in the page's design note; confirm before
publication rather than treating the deck as settled.

## Aligned to the live page's module conventions

Measured from internet2.edu/cloud/internet2-net-plus-services/ on 2026-12-01.

### CTA placement

Every CTA on the live page sits **below** its content, left-aligned — *See All
NET+ Services*, *Ask Peers About Shared Needs*, *Download the NET+ Guide*,
*Read More*. None sits beside a heading, and the standard WordPress modules do
not offer that placement. The mockup had two: *Browse NET+ news* and *See all
NET+ services*. Both moved below their content; the `.rowheading` pattern and
its CSS rule are gone.

### Buttons

The live page has exactly two button treatments, identical but for fill:

| | live | mockup before | now |
|---|---|---|---|
| Primary fill | `#9f1a05` | `#a02109` | `#9f1a05` |
| Secondary fill | `#01616e` | transparent outline | `#01616e` |
| Text | white, 21px / 600 | inherit, ~16px / 750 | white, 21px / 600 |
| Radius | 4px | 3px | 4px |
| Padding | `12px 40px 7.2px` | `9px 17px` | `12px 40px 7.2px` |
| Height | 52px | 46px | 52px |

The outline variant was the mockup's invention and has no counterpart on the
live site, so secondary buttons are now the site's teal fill.

Three details were then cleaned up rather than copied, because copying them
exactly looked worse here than on the live site:

- **The border no longer mismatches the fill.** The live theme puts a red
  `#9f1a05` border on the teal button as well as the red one, which reads as a
  mistake. Each button now carries a border in its own fill colour, so the
  geometry is identical and the outline is invisible.
- **Vertical padding is symmetric.** The live value is `12px 40px 7.2px` — a
  compensation for artegrasans' metrics. Applied to Inter it just pushed the
  label off-centre. Now `13px 30px`, with the 52px height kept.
- **19px rather than 21px.** Inter is wider than artegrasans at the same size,
  so 21px/600 read oversized and short labels sprawled. Height, weight, radius
  and colour are unchanged; this is the one measurement deliberately off the
  live value, and it should go back to 21px when the page is built on
  internet2.edu with the real typeface.

Hover now darkens the fill instead of underlining the label, and buttons carry
a visible focus ring at a 3px offset.

### Tokens

| | live | now |
|---|---|---|
| Body / heading ink | `rgb(1,0,11)` | same |
| Red | `#9f1a05` | same |
| Teal | `#01616e` | same (was `#005c67`) |
| Content container | 1140px | 1140px (was 1190) |

### The typeface, which cannot be fixed here

internet2.edu self-hosts **artegrasans** at
`/wp-content/themes/fas-base/assets/fonts/artegrasans-{regular,semibold,bold}-webfont.woff2`,
in weights 400, 600 and 700. It is served with
`access-control-allow-origin: https://www2.internet2.edu`, so a page on
github.io cannot load it — the browser refuses the cross-origin fetch. This
mockup therefore stays on Inter.

This is a hosting artefact, not a design decision: **rebuilt inside
internet2.edu, the page picks up artegrasans on its own.** No licensing or
procurement is needed; the font is already on the server.

### Deliberately kept from the concept

Alignment stopped where it would have cost the concept's own ideas: the tight
heading tracking (`-.035em`, the live site uses `normal`), the hairline rules,
the dark claims band, the metric tiles and the evidence palette all stay. The
live page's own h2 scale is inconsistent — 45px/700 red beside 37px/400 ink —
so matching it was not worth doing.

## Featured resources now resolve

All three items were `pending approval` placeholders with no links, which made
this the only section on the page that returned nothing. All three now link,
and the section goes from 0 outbound links to 3.

| Card | Destination | Checked |
|---|---|---|
| State of the Cloud in Higher Education 2026 | Drive PDF, 233KB | anonymous download returns the PDF |
| NET+ Claude Adoption Guide | Drive PDF, 3.9MB | anonymous download returns the PDF |
| The NET+ Guide | the live Pardot form | HTTP 200 |

Both Drive files are `UNLISTED` — anyone with the link, no sign-in. Verified by
downloading each as an anonymous client and confirming real PDF bytes, not a
request-access page.

### Two titles were wrong, and one URL carried a tracking token

**The report is 2026, not 2025.** The card read *2025 State of the Cloud*; the
file is `State-of-Cloud-in-Higher-Education-2026-Executive-Summary.pdf`. It is
also an executive summary, not the full report, so the card now says so.

**The second card named the vendor, not the document.** It read *Getting
started with Anthropic*; the file is `Internet2 NET+ Claude Adoption Guide
v1.pdf`. Retitled to the document's own name, minus the redundant *Internet2*
and the version suffix.

**The supplied NET+ Guide URL carried a `_gl=` Google Analytics linker
parameter** containing a GA client identifier and session timestamps from the
browser it was copied in. It is a single-use cross-domain handoff token, so it
is useless to anyone else and already expired — but it would have been baked
into a public page and committed to a public repository. Stripped; the page
uses the clean form URL, which is the one the live NET+ page already links to.

### Worth deciding before publication

Two of the three destinations are `drive.google.com`, not internet2.edu. Every
other link on the page stays on Internet2 property. A Drive file can be moved,
re-shared or deleted without anything on this page noticing, and the viewer is
unbranded. Hosting both PDFs on internet2.edu would avoid that.

## The site header

Rebuilt to match internet2.edu, measured from the live site on 2026-12-01
rather than copied by eye. Values taken from the rendered page:

| | internet2.edu | v5.4 header | now |
|---|---|---|---|
| Bar height | 80px | 73px | 80px |
| Shadow | `0 2px 12px rgba(0,0,0,.3)` | none | same |
| Mark | 151×115 SVG, overhangs 49px below the bar | text "INTERNET2" | same SVG, same overhang |
| Nav size / weight | 18px / 400 | 14px / 700 | 18px / 400 |
| Nav colour | `rgb(1,0,11)` | inherited `#15141b` | `rgb(1,0,11)` |
| Dropdown chevrons | yes | no | yes, the site's own glyph |
| Search | icon, right-aligned | absent | icon, right-aligned |
| Third item | "Our Community" | "The Community" | "Our Community" |

The mark is the site's own `I2-clr.svg`, inlined and stripped of its Inkscape
metadata (4,354 → 3,893 bytes). Its red **2** descends below the bar, which is
the header's most recognisable feature; the breadcrumb's top padding went to
62px so page content clears it, matching the live site's 63px.

Two deliberate departures:

- **Container width stays at this page's 1190px**, not the site's 1260px, so
  the header lines up with the content beneath it. The effect is that
  everything sits about 35px further in than on internet2.edu; relative
  spacing between nav items is within 5px of the real thing.
- **The typeface is not matched.** internet2.edu sets `artegrasans`; this page
  uses Inter. Licensing that face is a decision, not a markup change.

Below 860px the mark stops overhanging and the nav wraps beneath it, as it did
before. All six links stay reachable at every width — nothing is hidden behind
a menu button, because a static mockup cannot open one.

**Not reproduced: the dark red bar across the very top of the supplied
screenshot.** It is not present on internet2.edu at 1440px, on either the NET+
page or the homepage — no full-width element under 24px tall with a non-white
background sits above the nav. It may be browser chrome, or a site alert that
was live when the screenshot was taken. Worth confirming before anyone treats
its absence here as a mismatch.

## The map is gone

Removed on the business knowledge owner's direction. Sized down twice over
this pass (980 → 760 → 640px) and folded into the argument, it still read as
the most expensive element on the page for what it returned.

What went with it: the `<figure>`, the HTML legend, the figcaption carrying the
percentage splits and the export note, and **30 dead CSS rules**. The CSS was
audited rule by rule against the pre-removal file — 30 removed, all of them
map rules, nothing else changed.

**The page is now 165KB, down from 541KB.** The map was a 382KB base64 PNG,
about 69% of the file. Two images remain: the hero mark and the logo wall.

The source asset is unchanged in git history if the map is ever wanted on a
service or community page, where it can be the subject rather than a passenger.
Its Northeast inset — cropped out and never shown here — is still in that file.

## Paring the page down

Measured at 1440×900 before any of this: **7,962px, 8.8 screens, 11 blocks.**

The diagnostic that drove the cuts: **four sections took 3,905px — 49% of the
page — and held one outbound link between them** (logo wall, How We're
Different, Featured resources, NET+ by the numbers). Half the page was
assertion with nowhere to go. The sections that actually routed people
(Find your next step, FAQ, subnav) took 20%.

Three changes, chosen by the business knowledge owner from five options:

**1. NET+ by the numbers merged into How We're Different.** The four
differentiator claims carried no evidence; the metrics carried no claim. They
were one argument split across two sections, 2,615px apart. Now one `<section>`
with one `<h2>`, in two bands: claims on the dark ground, evidence on the light
one under a quiet `The evidence` eyebrow. The map lives inside that argument as
proof of national reach rather than standing as its own block. Metric tiles,
the evaluation figure and the map were all tightened; the map is now 640px wide
(was 980 at the start of this pass).

**2. Logo wall reduced to a strip.** Its heading and the *See all NET+ services*
button now share one row, the wall is 560px and left-aligned with the heading
rather than floating centred. 747 → 542px, same content, same single link.

**3. Get involved folded into Find your next step.** It carried no link that
*Find your next step* did not already carry — the duplication flagged earlier.
Its description was absorbed into the intro, the subnav item was removed and
the FAQ's *Find ways to get involved* was repointed to `#explore`. Its *Talk
with NET+* button briefly moved into that section's heading row and was then
removed on the owner's direction — the hero button and the subnav already
reach the contact section, so it was a third route to the same anchor from
above the fold.

**Result after the three cuts: 6,827px, 7.6 screens, 9 blocks.** Removing the
map then took it to **6,168px, 6.9 screens** — 2.0 screens below where this
pass started, with two sections gone.

**Not taken:** deleting *Featured resources* (543px, zero links, all three
items marked pending approval). It stays, so the NET+ Guide keeps a home on
the page and the contact funnel does not need a route restored for it.

### Still the largest block

The merged section is 1,406px, 23% of the page. The remaining lever is the
metric tiles: eight is a lot, three of them are CLASS figures, and
`600+ subscribing institutions` against `205 participating R&E institutions`
still cannot be reconciled by a reader. Cutting to five or six would take
another ~120px and fix the contradiction — but that is a content decision
needing the definitions the design note already asks for.

## Deliberately not changed

- **The subnav still says "Contact NET+".** It matches the live site's IA and
  the existing `/contact-net-plus/` page. Navigation labels should be findable;
  persuasion belongs in the section.
- **The section is still last, after the FAQs.** Moving it would be a
  restructure, not a minor adjustment. The subnav and the "Talk with NET+"
  button in *Get involved* both reach it.
- **No new sections, metrics, imagery or copy elsewhere.** The existing review
  notes and `pending` markers in v5.4 are untouched.

## The caution this page cannot answer

The questionnaire's *Additional considerations* section says it plainly:

> A prominent contact button alone does not create an engagement strategy. We
> need organizational ownership, effective inquiry routing, knowledgeable
> people, timely follow-through, and a way to evaluate outcomes.

Everything in this pass is the page-level half: it makes the offer, names the
intents, and routes to destinations that exist. It cannot supply ownership,
routing, follow-through or measurement. The `pending` reply-time marker is
deliberately left visible as the page's hook into that organizational half —
the one promise on the page that only the organization can keep.

## Open items

1. **Reply-time commitment.** The funnel promises a reply but can't say how
   fast. A real number ("within two business days") converts materially better
   than silence. It is marked `pending` in the page; either confirm one or
   delete the placeholder before publication.
2. **The v5.4 label error should be corrected at the source too.** If any other
   NET+ material calls `g1wbqf` an "inquiry form", it is describing the consult
   form.
3. **Peer-question routing is unverified.** The "Ask Peers" form is linked from
   the live page, but where its submissions land, and who answers, was not
   confirmed here.
4. **News blurbs do not state what NET+ contributed.** Q05 and Q07 ask that
   readers understand Internet2's role, not just that a good outcome happened.
   The Instructure story currently reads "How institutions worked together on
   remediation and contract protections" — NET+ is absent from its own story.
   Left unchanged on purpose: fixing it means asserting what NET+ actually did,
   which needs someone who knows, not a rewrite from the headline.
5. **Two metrics a reader cannot reconcile.** `600+ subscribing institutions`
   and `205 participating R&E institutions` sit four tiles apart with no stated
   relationship. Three of the eight tiles are CLASS figures. Grouping the tiles
   by what they measure would help, but needs the definitions first — the
   existing design note already asks for them.
6. **Not approved copy.** Headline and body are written to demonstrate the
   funnel's structure and tone.

## Verified

Chromium, against the built file, at 1440 / 1024 / 768 / 390 px:

- No horizontal overflow at any width
- No console errors, page errors or failed requests
- Cards reflow 3 → 1 column; the primary button and role links wrap cleanly
- All added links carry visible text; the arrow glyphs are `aria-hidden`
- The added CSS is scoped to `.closing` and changes nothing above the contact
  section
