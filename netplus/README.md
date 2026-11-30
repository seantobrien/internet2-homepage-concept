# NET+ Landing Page Concept — v5.5

A **minor-adjustment pass** over the supplied `NET-Plus-Landing-Page-v5_4.html`
mockup. The brief was explicit: stay inside the confines of the existing
internet2.edu site and the existing NET+ page, and change as little as possible.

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
| Read up first | Not ready to talk to anyone | Download the NET+ Guide |
| Send the NET+ team a note | Everything else | Contact NET+ page |
| IT / Procurement / Technology providers | Knows their role, not their question | The three existing role pages |

**Every destination already exists on internet2.edu.** The first three are the
live Pardot assets linked from the current NET+ page; nothing new has to be
built, bought or stood up for this section to ship.

| Link | URL |
|---|---|
| Schedule a Q & A Consult | `www2.internet2.edu/l/66332/2022-02-21/g1wbqf` |
| Ask Peers About Shared Needs | `www2.internet2.edu/l/66332/2022-02-21/g1wbqk` |
| Download the NET+ Guide | `www2.internet2.edu/l/66332/2022-02-17/g1w9dh` |
| Contact NET+ | `internet2.edu/cloud/internet2-net-plus-services/contact-net-plus/` |

## Deliberately not changed

- **The subnav still says "Contact NET+".** It matches the live site's IA and
  the existing `/contact-net-plus/` page. Navigation labels should be findable;
  persuasion belongs in the section.
- **The section is still last, after the FAQs.** Moving it would be a
  restructure, not a minor adjustment. The subnav and the "Talk with NET+"
  button in *Get involved* both reach it.
- **No new sections, metrics, imagery or copy elsewhere.** The existing review
  notes and `pending` markers in v5.4 are untouched.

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
4. **Not approved copy.** Headline and body are written to demonstrate the
   funnel's structure and tone.

## Verified

Chromium, against the built file, at 1440 / 1024 / 768 / 390 px:

- No horizontal overflow at any width
- No console errors, page errors or failed requests
- Cards reflow 3 → 1 column; the primary button and role links wrap cleanly
- All added links carry visible text; the arrow glyphs are `aria-hidden`
- The added CSS is scoped to `.closing` and changes nothing above the contact
  section
