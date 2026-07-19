# Life by Design Church — build notes

## v1 (generator)
Palette `forest`, theme "sunrise over green hills dawn purpose". Hero: "Live by / God's design."
Scripture: Genesis 1:27.

## Phase 2 — Lovable rebuild refine (2026-07-19)

Original site: https://lifebydesignchurch.lovable.app/ (screenshots supplied by operator).
Real assets and copy carried across; template placeholders replaced or removed.

**Carried across from the original:**
- Logo (`assets/img/logo.png`, `favicon.png`) — a tree growing from a pencil. Used in nav + footer,
  replacing the generic dot mark.
- Hero image (`assets/img/hero.jpg`) — sunrise over rolling green hills with a forking path.
  Replaced the generic Pexels hero.
- Vision: "Conquer the world. Preach the gospel. Live by God's design." — now the hero subhead and
  its own card in the new Vision & Mission section (`#vision`).
- Mission: "Win. Disciple. Equip. Raising transformed, empowered people to live God's way." — mission
  card, and the three words carry the gallery section (`#moments`): each image is captioned Win /
  Disciple / Equip instead of generic Worship/Prayer/Community.
- About copy — folded into `#welcome`.
- Three foundation scriptures as a set (Matthew 28:18–20, Romans 12:2, Genesis 1:26–30) — listed under
  the mission card.

**Signature moment — `#design`:** a pinned, scroll-scrubbed SVG line draws itself upward (echoing the
logo's pencil stroke) and blossoms into small branches/leaves at the top, while "You are not an
accident. / You were designed." fades in. Built with vanilla stroke-dashoffset + GSAP ScrollTrigger
scrub — no paid DrawSVG plugin. Degrades gracefully: with no JS or `prefers-reduced-motion`, the path,
branches and final line render fully visible immediately (see the reduced-motion block in
`css/style.css` and the "without JS they stay visible" contract already used by `.reveal`).

**Fire-language purge:** the base template's copy leaned on a fire/ember motif (eyebrow flame emoji,
"Fuel the fire", "there's room at this fire", "Youth on Fire", CSS/JS header comments referencing a
different church). None of that fits this church's actual sunrise/growth/design identity, so it's been
replaced throughout (eyebrow mark is now a small diamond; "Sow into the vision"; "there's room in this
story"; "Youth on Purpose"). The particle-canvas mechanism itself (`EmberField` in `js/main.js`) was
kept — it was already green/gold-toned — just the fire-specific copy around it was removed.

**Service times — verified via screenshot, not invented:** the original site's footer shows
"Sunday Worship: 9:00 AM & 11:00 AM" and "Wednesday Bible Study: 6:30 PM". That's what's published
(`#times`). The template's own default third service ("Life by Design Night", Fridays) was **not**
confirmed by any screenshot and has been removed rather than carried over.

**Not shown, and not invented:** street address, phone number, email. The old site doesn't have them
either. `tel:+27000000000` (a template placeholder) was removed from the Visit CTA. When the operator
gets real contact details from the pastor, add them to `#times` and the footer.

**Palette/type:** unchanged from v1 — Fraunces display + Inter body, forest green/gold accent gradient.
