# Internet2 Homepage Concept — V2 (Platform)

A second concept, revised against two sets of feedback: the discovery
questionnaire response (Sean O'Brien, November 2026) and the CEO's criteria.

**Live:** https://seantobrien.github.io/internet2-homepage-concept/v2/
**V1 remains at:** https://seantobrien.github.io/internet2-homepage-concept/

V1 is unchanged and stays at its original URL, because the questionnaire cites
that link as a reference. V2 is a separate page, not a replacement.

## The biggest change: the map is gone

V1 led with a full-bleed national fiber map. The questionnaire is explicit that
this was never the recommendation:

> The network visualization in my concept is a placeholder, not a recommendation
> that networking should define us. Networking is one component of a much broader
> technology portfolio.

and lists "overly network-centric designs" under what doesn't work. So V2 does
not lead with the network. The hero carries a **platform stack** instead — four
layers, the breadth of the portfolio at a glance, with the network as layer 01 of
four rather than the whole identity.

This reverses the direction of the last round of work on V1, where the map was
being made topologically accurate against Internet2's published topology. That
accuracy work is still valid and still live in V1; it just argues for the map
being a *supporting* element on a service or network page, not the homepage's
organizing image.

## What each section answers

| Section | Feedback it responds to |
|---|---|
| Masthead: search field always visible, "Talk to an expert" as a standing CTA | Q11 findability beats messaging; Q03 contact is hard to find; CEO: CTAs obvious |
| Hero: platform stack, not a map | Q14 Direction C "Platform"; network is one component |
| Intent router (4 bands) | Q08–Q10 audiences defined by intent, not job title or org structure |
| Portfolio: one searchable, filterable index of 17 services | Q03/Q12 "no dedicated homepage module directing people to products and services"; CEO: consolidate units under one umbrella |
| Impact ledger: four figures with sources, then three stories | Q05 quantitative before qualitative; Q07 Internet2's own contribution stated |
| Engagement path (5 steps) | "Additional considerations" — an engagement funnel that isn't a sales funnel |
| Newsroom: one module | Q01/Q02/Q12 — today two news modules and two events modules; here one |
| Contact: four routed paths | Q03 "a real person who can understand the visitor's needs"; effective inquiry routing |
| Footer IA | CEO: one umbrella; easy access to press releases and blogs |

Each impact story states **what Internet2 contributed** before the result, which
is the gap the questionnaire identifies: readers should understand what Internet2
did, not just that a good outcome happened somewhere nearby.

## Figures, and where they come from

The homepage asks for quantitative evidence, so these are real numbers rather
than lorem-ipsum. Verify before any external use.

| Figure | Source |
|---|---|
| 138 Tbps dedicated AI research network | Named in the questionnaire as a published Internet2 story |
| ~500 staff hours saved by NET+ evaluations | The IU graduate business study cited in the questionnaire |
| 910+ Gbps public peering capacity | [Internet2 Cloud Connect](https://internet2.edu/services/cloud-connect/) |
| 7 interconnect sites | [Cloud Connect](https://internet2.edu/services/cloud-connect/) — Ashburn, Chicago, Dallas, Los Angeles, Newark, San Jose, Seattle |
| 100+ countries | [Network Infrastructure Topology, Sept 2025](https://internet2.edu/wp-content/uploads/2025/09/NetworkMap-9-25.pdf) |
| 400G today, 800G underway | Internet2 network infrastructure updates |

Service names in the portfolio are real Internet2 offerings. The four-group
structure is this concept's proposal, not Internet2's published taxonomy.

## Swapping the palette

The CEO asked that a future palette be easy to drop in. Every colour is a token
in one block at the top of the stylesheet, split in two:

- **Brand ramp** — the raw palette. Replace these on rebrand.
- **Semantic** — what the page actually references (`--action`, `--ink`,
  `--surface-dark`). Leave these; they re-point themselves.

No rule outside that block uses a raw hex. Changing `--brand-500` alone
recolours every CTA, chip, rule and accent on the page; this is covered by a
test. A full rebrand is roughly 12 values.

## Verified

Chromium, against the built file:

- 1680 / 1440 / 1280 / 1024 / 860 / 640 / 390 px — no horizontal overflow
- Masthead holds mark, search, CTA and menu inside a 77px bar at 1440 → 360px
- Portfolio search and category filters, live result count, empty state
- One-token palette swap repaints the CTAs
- No console errors, page errors or failed requests
- Single `h1`, header/main/footer landmarks, skip link, alt text on every image,
  no unlabelled buttons

Two bugs were found and fixed during that pass: the logo is 175×135 and was
being sized by width, which made it taller than the bar it sits in (V1 has the
same latent issue); and between 860–1180px the nav, search and CTA squeezed
until their labels wrapped and the bar grew to 116px — the nav now collapses
into the menu button before that point.

## Known gaps

1. **Impact data is the organizational bottleneck, not the design.** The ledger
   holds four figures because four are readily sourced. The questionnaire makes
   the point directly: impact can't be communicated better until it is collected.
2. **Four portfolio groups are a proposal.** Whether NET+, Trust & Identity,
   network and research services are the right four top-level buckets is an IA
   decision that deserves card sorting, not a designer's guess.
3. **Search is client-side over 17 items.** Real search needs the metadata layer
   the CEO describes; this demonstrates the interaction, not the engine.
4. **Still card-adjacent in places.** The questionnaire warns against generic
   AI-generated layouts. The ledger, intent bands and hairline service rows push
   away from card grids, but the impact stories and engagement rows are still
   rectangles in a row. A distinctive visual identity is design work beyond a
   structural concept.
5. **Navigation links are inert.** Anchors move within the page; nothing points
   at real destinations.
6. **Not approved copy.** Headlines and descriptions are written to demonstrate
   structure and tone.
