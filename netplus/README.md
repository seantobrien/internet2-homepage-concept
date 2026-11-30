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
5. **Not approved copy.** Headline and body are written to demonstrate the
   funnel's structure and tone.

## Verified

Chromium, against the built file, at 1440 / 1024 / 768 / 390 px:

- No horizontal overflow at any width
- No console errors, page errors or failed requests
- Cards reflow 3 → 1 column; the primary button and role links wrap cleanly
- All added links carry visible text; the arrow glyphs are `aria-hidden`
- The added CSS is scoped to `.closing` and changes nothing above the contact
  section
