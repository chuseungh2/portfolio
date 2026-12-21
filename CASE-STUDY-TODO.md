# Case study TODOs

Everything Kelly needs to fill in, hand off, or confirm across the four case-study pages.
Ordered by priority — top items matter most.

> Unresolved **factual conflicts** (where two sources disagree and picking one would be
> guessing) are not in this file — they're in **`docs/NEEDS_MY_VERIFICATION.md`** in the
> project root, one entry each with the conflicting versions side by side.

**Since 2026-12-21 the open questions live only in this file, not in the HTML.** The site's source
is public, and a reviewer who opens view-source was seeing 26 `[Kelly: …]` notes. They were moved
verbatim into the table below, each with its page and section, so nothing was lost. Don't add new
`.inline-note` spans; add a row here instead. (The `.inline-note { display: none; }` rule stays in
`styles.css`, so an old note that slips back in is still hidden.)

**Current count: 0 notes in the HTML · 29 open questions in the table below (26 moved out of the HTML, 3 new).**

---

## 2026-12-21 (later) — Today's Stock: the v1.3 KakaoTalk reply as evidence

- Kelly approved adding **one** real capture to `07 Outcome`, right after the two Test 3 quotes:
  `kakao_feedback_3.jpg` from the public `todays-stock` repo, saved as
  `assets/images/todays-stock/ts-v13-kakao-feedback.jpg` (1266×880, `figure.is-chat`, max 560px).
  It shows only the "엄마" label and the two messages already quoted.
- **Not used:** `kakao_feedback_1/2` (the GPT answers in them name real holdings, which the page hides
  as [종목]) and `mom_using_gpt.jpg` (her face). The no-screens decision in `CLAUDE.md` still stands;
  this is evidence of the result, and `CLAUDE.md` now records the exception.
- Home order unchanged (Breathe With Me first): one evidence image doesn't change that the page is
  mostly text. CSS/JS version bumped to `v=20261221b`.

---

## 2026-12-21 — Home and case pages compared against hired portfolios, then tightened

Kelly compared the site with four portfolios that recruiters rate well (Devayani Gadgil, Suleyman
Sarigoz, Elly Hsieh, Gloria Ha) and approved a fix list. Applied:

- **Home work index:** three featured cases, then "More work". Order: 01 Breathe With Me · 02 Today's
  Stock · 03 Scrim · 04 Health U · 05 Performing Wellness · 06 Asah. Breathe With Me leads because it is the
  one case with screens, a result and a lead role all in place today. Every case page's eyebrow number and
  "Next case" link follow this order; Asah still points back to the work index.
  - **When to swap 01 and 02:** if Today's Stock ever gets real evidence images (see "Not done" below),
    move it to 01. Scrim can move up after the five-person usability test.
- **Thumbnails are real work now** (`assets/images/home/thumb-*.jpg`, 1200×900, built from the screens
  already on each case page, on that case's old tone colour). **Today's Stock still has no screenshot:** its
  thumb sets three real conversation starters as type, in line with the no-screens decision in `CLAUDE.md`.
- **Result line** on the Breathe With Me and Today's Stock rows (each case's own Result cell). Not on Scrim:
  its result rests on one tester.
- **Hero:** same headline at the same size; height trimmed so "Selected work" starts on the first screen.
  Sub-line: "UX design student at SCAD / AI/UX · Seeking a Summer 2027 internship". Scroll cue removed.
- **Closing:** "Let's talk." plus "I'm looking for a UX internship for Summer 2027."
- **Playground:** Rhino "coming soon" card commented out (restore markup is in the comment); PAWSE and
  Sneaky Cactus are now 03 and 04, their page eyebrows too; grid is 2×2.
- **Performing Wellness home pill:** "cultural probes" removed (the probe was never fielded, see the
  2026-08-28 correction); now "Team of 4 · 40 interviews, 27-spread client book".
- **Case pages:** the four-cell TL;DR now comes before the hero image, and the hero image sits in its own
  `.case-hero-media` section capped near one screen. Scrim and Health U heroes are now the landscape
  composites `scrim-hero-trio.jpg` / `healthu-hero-pair.jpg` (same screens as the thumbs) instead of one
  very tall phone. Landscape figures and the persona stack in narrow text sections may run wider than the
  text measure on desktop. Text column width is unchanged; no sidebar was added (Kelly's call: revisit later).
- **Trimmed, delete-only:** Scrim Context (the "getting worse at once" trend claim, which single-year figures
  can't support, a not-X-but-Y line, the Constraints line that repeated the meta strip) and Research (the
  repeated statistics). Scrim's competitor paragraph became a three-row table built only from what the
  paragraph said; the persona cards moved up from 5a into Research and replaced the long persona list.
  Today's Stock: a Context paragraph that Research finding 1 repeats. Performing Wellness: one summary
  line, one paragraph of stats that the spread right below already shows, one closing line. Health U: one
  filler sentence. Decisions, Outcome and Reflection were not touched anywhere.
- **Fixes:** Health U Result no longer mentions the grade (the no-grades call from 2026-08-28 had missed this
  cell). Scrim My role said Asah was where Kelly "led the backend" and that every Asah screen was hers; now
  "built the backend with a teammate" and the shared-screens claim names Health U only. Scrim before/after
  captions now say "Before tapping Join / After tapping Join". "kick-box" → "kickboxing" in an alt text.
  Breathe With Me links Hick's law to lawsofux.com.
- **Not done, waiting on Kelly:** Today's Stock evidence images (KakaoTalk captures are real evidence, not
  mock screens, but adding them reverses the documented no-images decision, so it needs Kelly's yes),
  the duplicate Event Detail / Home screens on Scrim and the duplicate dashboard on Health U (each copy has a
  different job: walkthrough vs. before/after or hero), and every content question in the table below.

### Open questions (moved out of the HTML 2026-12-21)

| Page | Section | Question |
|---|---|---|
| scrim | 04 Goal | [Kelly: this is my read of your implicit success bar, built from your own copy in Decisions 01-03 — confirm it's right or rewrite it. If the final critique set a more specific bar (a rubric, a professor's stated expectation), that's worth naming here instead.] |
| scrim | 07 Outcome | [Kelly: worth naming which features the critique actually singled out, if you remember — that's a stronger sentence than the general one above. Also still open: was there a second testing round between midterm and final, and if so what came out of it? And if the actual too-quiet confirmation screen still exists in Figma's version history, export it as scrim-event-joined-before.png and I'll swap it in here for a true before/after of the fix itself; right now this pair shows pre-tap → post-tap of the current design, not the original broken state.] |
| todays-stock | top (hero / snapshot) | [Kelly: start date — replace this dd with e.g. "Apr – May 2026"] |
| todays-stock | top (hero / snapshot) | [Kelly: class name/number and professor — e.g. "AI 201, Prof. ___"] |
| todays-stock | 01 Context & problem | [Kelly: class timeline or any other course constraints worth naming here] |
| todays-stock | 03 Research | [Kelly: two re-interview quotes in your research notes are marked paraphrased rather than verbatim, so they are deliberately not quoted anywhere on this page. If you have the exact wording, they'd strengthen this section.] |
| todays-stock | 06 The design | [Kelly: the third starter names a specific holding in the real build; it's shown as [종목] here per the privacy call. Confirm, or give a generic phrasing you'd rather use.] |
| health-u | 07 Outcome | [Kelly: worth naming which features the professor actually singled out, if you remember — that's a stronger sentence than the general one above.] |
| breathe-with-me | 01 Context & problem | [Kelly: how long was the hackathon (24h, a weekend)? And how many teams entered, if you know?] |
| breathe-with-me | 04 Goal | [Kelly: this is my read of the goal from the prompt and your slides. Change it if your team set a different bar.] |
| breathe-with-me | 05 ★ Decisions & tradeoffs | [Kelly: confirm the three-activity limit was a deliberate choice for this reason. If it wasn't, delete that paragraph.] |
| breathe-with-me | 05 ★ Decisions & tradeoffs | [Kelly: is the screen below the one people see when they leave, or the Talk button's screen? If you have a capture of the exit message, add it here.] |
| breathe-with-me | 08 Reflection | [Kelly: these two lines are my read. Rewrite them in your words, and add what was hardest about leading the team of six.] |
| performing-wellness | 01 Context & problem | [Kelly: the willingness-to-pay figure above is a millennial stat, not Gen Z — if the team's actual proposal doc had a Gen-Z-specific number for this, swap it in; otherwise "millennials" reads as accurate framing for the pre-pivot direction.] |
| performing-wellness | 01 Context & problem | [Kelly: send the full-size "Green Generation, Grey Choices" screenshot and I'll uncomment the figure above — save it to assets/images/performing-wellness/pw-early-direction.png.] |
| performing-wellness | 01 Context & problem | [Kelly: checked 2026-08-27 — the client book itself doesn't cite a source for any of the 76/68/72/64/61/46/81/74/70% figures on this spread (it just says "Research shows that…"), so I couldn't verify or attribute them independently; I kept them because they're the numbers in the actual spread shown above, and changing them would put the copy at odds with the image. Section 03 below names McKinsey/Pew/UNICEF/Cybersmile as secondary sources generally — if you or the team have notes on which figure came from which source, send them and I'll add footnotes.] |
| performing-wellness | 02 My role | [Kelly: two things would strengthen this section a lot, and only you know them — (1) roughly how many people did you have to reach out to, to land the full pool? A ratio like "reached ~120 to schedule 40" is the kind of concrete number recruiters read as real. (2) Did anything go wrong in recruiting or scheduling — no-shows, a skewed first wave you had to correct for? A recovered mistake is worth more here than a clean number.] |
| performing-wellness | 04 Goal | [Kelly: this is my reconstruction of the implicit bar, built backwards from how the book is actually structured (the fact that it ends in six named opportunity areas rather than a summary). If the course set an explicit rubric or the professor stated a different standard, name that instead — it beats my inference.] |
| performing-wellness | 05 ★ Decisions & tradeoffs | [Kelly: why didn't the probe get fielded — time, scope, the professor's call, IRB/consent, something else? One clause naming the real reason would make this paragraph much stronger. I deliberately left it out rather than guess.] |
| performing-wellness | 05 ★ Decisions & tradeoffs | [Kelly: I've written this section at the level of "decisions the study made," since the proposal doc assigns the research plan to Bailee and I don't know who specifically wrote the discussion guide or proposed the probe. Decision 01 is unambiguously yours (recruiting was your role), and you ran interviews under 02 and 03's questions same as everyone else. If you personally proposed the probe or wrote either quoted question, tell me and I'll attribute it to you directly — right now this is the defensible shared-team framing.] |
| performing-wellness | 06 The synthesis & the book | [Kelly: save the Private Wellness affinity-wall screenshot you sent as assets/images/performing-wellness/pw-affinity-wall.png (exact filename) and I'll uncomment the figure above — it's currently commented out so nothing looks broken.] |
| performing-wellness | 06 The synthesis & the book | [Kelly: confirm this framing reads right — that Sensory Cues was never meant to be filled in for this assignment, versus something the team ran out of time for. If it's the latter, say so and I'll adjust the wording.] |
| performing-wellness | 07 Outcome | [Kelly: how did the final presentation/critique go — professor feedback, class response? I've already used the probe-plan doc you sent (Decision 03); the affinity-wall figure in 6a is still commented out, waiting on a readable screenshot — if you have a shot of the team presenting, that'd be a good addition here too.] |
| asah | 04 Goal | [Kelly: once there's real usage, replace this with an actual measurable bar — activation rate, retention, something a number can hit.] |
| asah | 09 Reflection | [Kelly: this is your friend's story, so check the wording — I wrote it from what you told me and kept it short on purpose. Change anything that isn't right.] |
| asah | 09 Reflection | [Kelly: add the reasons you decided not to launch. Said plainly, they make a strong ending for this case.] |
| breathe-with-me | 05 Decisions | (new) ChatGPT suggested six calming activities (Figma "GPT Responses"); the team used three. Why those three? This would be the page's "AI suggested / we changed" line. |
| scrim | 08 Reflection | (new) "What I'd do differently" lists new features. What would you do differently in the process itself? |
| asah | meta strip | (new) Start date: résumé says Mar 2026, the page says Feb 2026. Which is right? |

---

## 2026-12-21 — About: portrait, How I work, highlights

- **Portrait** on `/about/` (hero, right of the name; above it on phones) and on the home About grid.
- **02 How I work** rewritten from Kelly's answers: research across Claude, ChatGPT, Gemini and NotebookLM depending
  on the question, checked against sources she finds herself; design and prototyping in Figma; AI coding tools only
  when an idea needs real code (Shape vs. Letter test, Deloitte web prototype). "I prototype with AI every day" was
  wrong (she prototypes in Figma) and is gone.
- **Highlights list** under it, facts already on the site or resume only: Deloitte UX team lead (7 people),
  SCAD Hack IX 3rd place as team lead, Today's Stock 3 versions / 3 test rounds, two Arduino objects.
- **Contact line**: "Ask me about designing with AI, or what I'm crocheting this week."
- Name pronunciation line: considered (references Xhulia, Elly) and **dropped** by Kelly. No English spelling gives
  the Korean vowel in 승; "sung" reads as 성.


## 2026-12-19 — PAWSE and Sneaky Cactus get their own pages

- **New pages `/pawse/` and `/sneaky-cactus/`**, linked from Playground cards 04 and 05 (the cards are links
  again; `.is-static` is no longer used on the home page but the CSS rule stays for future physical pieces).
  Lighter than a case study: hero lookbook, meta strip, five short sections, demo video, next-link.
- Sources: Kelly's Google Drive, UXDG 325 Project 1 and 2 folders (lookbooks, demo videos, process books).
  Videos re-encoded under 3 MB (`assets/video/pawse-demo.mp4`, cropped back to vertical; `cactus-demo.mp4`).
- **Privacy:** the PAWSE cardboard photo was cropped so a classmate's face in the background is out of frame.
  The roommate is not named on the site (the process book names her). Both demo videos show a person:
  **Kelly confirmed 2026-12-19 that both are OK being on the public site.** Videos stay.
- **Sneaky Cactus role — resolved the same day.** Kelly: it was a true team project, and both of them did
  every part together (idea, making, and the rest). "My role" now reads "Equal partner: idea, design and build,
  all shared". The "(Key)" next to Chanhwi's name in the process book is not a lead role. The page keeps "we"
  throughout. Count back to 26.
- Each page has one "AI suggested / I changed" line: PAWSE (AI form renders → kept the barrier arm, dropped
  the box), Sneaky Cactus (Meshy mesh → rebuilt the inside, split the head after the print).

---

## 2026-12-19 — Home first impression: hero, case order, Today's Stock list fix

- **Hero** now reads "Warm enough to use, credible enough to trust." (Kelly's own positioning line,
  moved up from the About heading). The home About heading became "Making AI feel less like AI.",
  also her own words from the About paragraph, so the two don't repeat.
- **Case order:** 01 Scrim · 02 Today's Stock · 03 Health U · 04 Breathe With Me · 05 Performing
  Wellness · 06 Asah. Asah moved last because it ended in May 2026 and Kelly's part was backend.
  Each case page's eyebrow number and "Next case" link follow the new order; Asah is now the one
  that points back to the work index.
- **Bug fixed:** Today's Stock "The shape of an answer" list was a 2-column grid, so the text after
  each `<strong>` fell into the 46px number column, one word per line. Now a block with the number
  absolutely placed; checked at 1440px and 390px.
- No inline notes added or resolved; the count is unchanged.

## 2026-12-11 — About page and two Arduino pieces in the Playground

- **New page `/about/`.** Copy approved by Kelly in chat: why AI/UX (Today's Stock, built for her mom), how she
  works with AI (a record of rejected AI suggestions; sixteen test versions on Shape vs. Letter, stated as that one
  project), off-screen making (PAWSE, Sneaky Cactus, knitting, travel for food), and that she's looking for a
  summer 2027 UX internship. Linked from home About ("More about me →") and added to `sitemap.xml`.
  The nav on case pages still points About to `index.html#about`, which now links on to `/about/`.
- **Playground cards 04 PAWSE and 05 Sneaky Cactus** (UXDG 325, Fall 2026). PAWSE is solo; Sneaky Cactus was
  made with Chanhwi Oh, credited on the card. Both are `.play-card.is-static` (full opacity, no hover lift)
  because there's nothing to open on the web yet. Restore steps are in the HTML comment above card 04.
- **Home Tools line:** Arduino added, and the `[Kelly: edit if you want]` note removed. Count 27 → 26.
- **Waiting on files** (added to the parked-image table below): portrait (already listed), a knitting photo,
  and the PAWSE / Sneaky Cactus lookbook images and demo video from Kelly's Google Drive.

---

## 2026-12-11 — Breathe With Me: research checked against the papers

- **The research note is resolved.** The team's Figma (Hackathon-ix, "Articles" and "GPT Responses" sections) listed the
  sources. Each one the page uses was checked against its abstract and linked by DOI: Kjærvik & Bushman 2024
  (Clin Psychol Rev, 154 studies), Shao et al. 2024 (Mindfulness, 31 studies), Kapp et al. 2019 (Autism),
  Li et al. 2023 (Front Psychol). Two corrections to the old one-liners: the 2024 review compared arousal-raising
  *and* arousal-lowering activities and measured anger, not stress; Kapp et al. is about rocking and other stims
  in autistic adults, not "slow rocking", and Maya has ADHD, so the page now says it's a less direct fit.
  Breathing's effect on negative emotion was small in Shao et al., and the page says so.
- **Not used:** the HRV biofeedback trial (5 weeks of daily training, not a single break), the JMIR ADHD game
  (a usability study, no effectiveness data), Denson et al. 2012 (anger rumination vs. distraction; fits, but
  the page doesn't need it yet).
- **Open question for Kelly (not an inline note yet):** the Figma's first user flow was a punching game (punch a
  dummy that apologizes, then leave the room). The shipped app is breathe / squeeze / sway. If the team dropped
  the punching idea because of the venting research, that's the strongest decision on the page.
- Count 28 → 27.

---

## 2026-12-10 — Breathe With Me added; every case gets a 4-cell TL;DR

- **New case 06, `breathe-with-me/`** (SCAD Hack IX, 3rd place). Images in `assets/images/breathe-with-me/`
  (status bars cropped off; the hero is a two-phone mockup), the pitch film in `assets/video/bwm-vision.mp4`.
  Home row 06, Today's Stock's "Next case" now points here, sitemap updated.
  Its 6 inline notes ask for: hackathon length and team count · links to the two papers and a check of
  their one-line summaries · whether the goal matches what the team set · whether three activities was a
  deliberate limit · whether the support card is the exit screen or the Talk screen · Kelly's own words for
  the reflection.
- **Snapshot is now four cells on all six cases: The problem · My role · Key decision · Result.** Reviewers
  give a case a minute or two, often on a phone, so role, the headline decision and the result have to be
  readable before any scrolling. Every line was taken from that page's own sections; nothing new was claimed.
  `docs/case-study-structure.md` records the rule.

---

## 2026-12-09 — Asah ended, Scrim onboarding corrected

- **Asah stopped in May 2026 and won't launch.** Status, timeline (Feb – May 2026), type, `06 How it works`
  and `08`/`09` now describe it in the past tense. "What's next" became **"Where it ended"**, with a new
  inline note asking for the reasons it wasn't launched. The old `08` note (show it to 3-5 founders) was
  removed, since that's no longer possible. Asah count stays at 3.
- **Home row for Asah:** "backend lead" → "backend", to match the case page's own role line (backend built
  with a teammate).
- **Scrim onboarding is four questions, not three** (Figma Hi-fi: interests, experience level, how often you
  play, what you're looking for). There was no "availability" question. Fixed in `05`, the decision h3, the
  flow list, and a persona caption.
- **Count recounted from the HTML:** todays-stock has 5 notes, not 6, so the total was already 22 before this pass.

---

## 2026-08-28 — client book replaced with the credited version

Kelly sent an updated `Client_Book_IDUS215.pdf`. Diffed it against the one already hosted; the
changes are on four pages and they matter more than "added a name":

- **p1 (cover)** now credits **GROUP 3 — Chanhwi, Seunghee, Diana, Bailee**. The old cover had no
  credit at all.
- **p2 and p3** drop the unreplaced template placeholders `BY AUTHOR` and the running header
  `BOOK TITLE BY AUTHOR NAME`. These were flagged after the first upload; they're now gone.
- **p6** fixes a garbled sentence: "As the first wellness differently generation to grow up
  entirely alongside social media" → "As the first generation to grow up entirely alongside social
  media, Gen Z…"

Two site images are rendered from changed pages and were re-exported at their existing dimensions
so no HTML changed: `pw-book-cover.png` (1120×1587, right page only) and
`pw-secondary-research.png` (2240×1587).

**The hosted PDF is now the original file, unmodified (19MB), not a re-compressed one.** The earlier
6.2MB version was built by rasterising each page, which silently destroyed selectable text. For a
research report that a reviewer might want to search or quote from, keeping the text layer is worth
the extra megabytes; it is a click-to-open deliverable, not a render-blocking page asset. Verified
after the swap: 27 pages, text extracts cleanly, zero placeholder hits.

## 2026-08-28 — em-dashes removed site-wide, and the client book is now hosted

**Every em-dash is gone from the site: 322 of them, across all six pages** (PW 95, Today's Stock 62,
Asah 54, Scrim 53, Health U 45, home 13). Kelly's call, acting on `docs/PORTFOLIO_AUDIT.md` section
B, which flagged em-dash density as the main reason the copy read as AI-generated. This reverses a
standing invariant in the root `CLAUDE.md`; that file has been updated so a future session doesn't
restore them.

Not a find-and-replace. Every one was rewritten in context, choosing the punctuation the sentence
actually needed: a comma before a conjunction, a colon before a list or an explanation, a full stop
where the clause was independent, parentheses for a true aside. Compound hyphens (hi-fi, 27-spread,
semi-structured) are untouched. Some structural dashes became the site's own middot instead
(`<title>` name/role separators, the `01 — 05` section range became `01 / 05`), and the decorative
leading dashes on section labels (`— About`, `— The problem`) were simply dropped.

⚠️ **`content-*.md` still contains 340 em-dashes and is now out of sync with the HTML.** Copying
copy out of those files verbatim will reintroduce them. Flagged at the top of the root `CLAUDE.md`
too. Worth a cleanup pass when there's time; nothing visitor-facing depends on it.

## 2026-08-28 — Performing Wellness: five more book spreads and the full PDF

Kelly asked for more of the book's interior and a way to read the whole thing.

- **The client book is now hosted**: `assets/docs/performing-wellness-client-book.pdf`, linked from
  a new `Deliverable` row in the meta strip and inline in `07 Outcome`. Rendered down from the
  18MB original to 6.2MB (pages rasterised at 1600px, JPEG q0.72); body text was checked at zoom
  and is still fully legible. New `.case-doc-link` style in `styles.css`.
  **Note this is a team deliverable now public** (Bailee, Diana, Chanhwi, Kelly) — Kelly approved.
- **Five spreads added** from the source PDF, none of which were being shown before:
  `pw-emotion-authentic` (the other half of the emotional core, next to *constructive*),
  `pw-benefit-connected` (a Benefits-layer spread), `pw-feature-honest` (a Features-layer spread),
  `pw-divider-benefits` (a green divider — `6d` argues for these and previously showed none), and
  `pw-social-impact` (the closing Social Impact / Bibliography spread, which also puts the book's
  real sources on screen: McKinsey, Medicat, Cybersmile, Pew, UNICEF).
- Source of all of them: `Documents/Y2/Spring/IDUS 215/Client_Book_IDUS215.pdf`. Its path
  independently confirms the Spring 2026 timeline.

---

## 2026-08-28 — CORRECTION 2: "behavioral & interaction analysis" was not a separate method

Kelly shared the original research-aim statement from the proposal. It names **three** methods:
content and visual analysis of wellness posts, surveying, and interviewing. The site's `03 Research`
was listing a fourth executed method, *Behavioral & interaction analysis* ("examined what users do
with the content once they've seen it: whether a saved routine becomes a routine, or just a save").
Kelly confirmed that was **asked inside the interviews and surveys, not run as a separate
analysis** — the same class of overstatement as the probe.

Fixed:
- The standalone `Behavioral & interaction analysis` paragraph is deleted.
- Its substance moved into the Surveys paragraph, worded so it does not pick an instrument Kelly
  didn't name: "was asked here and in the interviews rather than observed separately." A first pass
  attributed it to surveys alone; that invented specificity and was corrected.
- The method count line goes from "Four methods in the field and a fifth on paper" to
  **"Three methods in the field and a fourth on paper."** (Secondary research is framed separately,
  as sitting underneath all of it, so it isn't in the count.)
- The meta strip's `Methods` row already listed only the three plus the unfielded probe, so it
  needed no change.

**Not changed, by Kelly's call: the framing of the research question.** The proposal is directional
— *"examine **how** Gen Z performs wellness"* and *"**We will challenge** the authenticity of
digital wellness culture"* — while the site presents an open question ("Is wellness something this
generation practices, or something it performs?"). The site does already admit a prior position in
two places ("a hunch about performative wellness"; "interrogate that assumption rather than
illustrate it"), so it isn't hiding the stance. Kelly chose to leave the copy and prepare the
answer verbally instead; the script lives in `docs/INTERVIEW-SCADASK-2026-08-28.md` under question
6-a.

## 2026-08-28 — CORRECTION: the cultural probe was never fielded

**This was the most serious factual problem the site has had.** Kelly confirmed the *Post vs.
Reality* cultural probe was **designed but never run**. The page had been describing it in the
past tense throughout, as one of five methods that produced data. Worst of all, `08 Reflection`
claimed: *"The 70% 'gap between my real life and the vibe I post' finding only holds up because it
came from people's own paired photographs."* Those photographs do not exist. One interview
question — "can I see the paired photos?" — would have collapsed it.

Corrected in nine places:

| Where | Was | Now |
|---|---|---|
| Meta strip `Methods` | "…cultural probes…" listed among executed methods | "…plus a cultural probe designed but not fielded" |
| Snapshot outcome | "A **five-method** study across 40 interviews, surveys, and cultural probes" | "A mixed-methods study across 40 interviews, surveys, and content analysis" |
| `03 Research` intro | "Five methods, each doing a job…" | "Four methods in the field and a fifth on paper…" |
| `03 Research` probe para | past tense, "asked participants to capture…" | designed to; "written up in full and never fielded. Nothing in the findings below rests on it" |
| `04 Goal` | "why the cultural probes and the content analysis exist" | "why the content analysis exists, and why the probe got designed even though it never ran" |
| Decision 03 body | "The cultural probe **we ran**… participants captured…" | "The cultural probe **we designed**… a participant *would* capture…" |
| Decision 03 "what that buys" | "What that buys is…" (observed) | "What that **would** buy is…" (conditional) |
| Decision 03 tradeoff | "Compliance is never complete: some people log diligently, some send one pair and stop" — implied real compliance data | reframed: "It never went to participants — the plan is where it stopped… designing the right instrument and fielding it are two different accomplishments, and this project only has the first" |
| `08 Reflection` | the paired-photographs claim above | "What I can't claim is that the probe carried any of it… the 70% finding rests on what people described in interviews, not on paired photographs" |

Also: the probe-plan figure caption now ends "This document is as far as it got — it was never
fielded," and the moot `[Kelly: how did probe compliance go?]` note was deleted.

**One new note added, deliberately:** Decision 03 asks *why* the probe wasn't fielded (time, scope,
professor's call, consent?). A first pass at this correction invented "the quarter ran out" as the
reason — that was removed. Kelly said only that it wasn't run, not why.

## 2026-08-28 — Scrim and Health U: both are hi-fi Figma prototypes

Kelly confirmed she built both prototypes and did the interaction linking herself, and both are
hi-fi (not wireframes, despite the Scrim file being named "Scrim Wireframe").

- **Scrim** `Status`: "Course project" → "Course project — hi-fi Figma prototype, not a coded app."
  Resolves the long-standing ambiguity in "most of the build." `My role` and the `02` body copy
  both dropped "most of the build itself" in favour of "the screens and the interaction linking
  that makes it clickable are both mine" — accurate, and it survives the follow-up question
  "so did you code it?"
- **Health U** `Status`: "design and demo only, never built" → "hi-fi Figma prototype, never
  built." Resolves the note asking whether anything was prototyped beyond the Figma designs.

---

## 2026-08-28 (later still) — probe plan, persona crops, Figma links

Ahead of the SCADask interview, four things landed:

1. **Performing Wellness timeline and professor confirmed.** `Timeline` is **Spring 2026** — the
   previous "Summer Quarter 2026" was a bad inference from the Miro board's `2026-SQ` title;
   Kelly confirms SQ meant *Spring* Quarter. `Context` now reads "IDUS 215, Prof. Craig Stehle,"
   matching Scrim's "GRDS 323, Prof. Baker" format. Two inline notes resolved.
2. **`pw-probe-plan.png` now exists.** Built from the two-page Cultural Probe Plan PDF Kelly sent,
   rendered at 3× and composed as a 2-up spread (page 2 padded, not rescaled, so both pages stay
   at the same scale). The figure in Decision 03 is uncommented; its inline note is resolved. This
   is the strongest single artifact on the page for a research reader — it corroborates every
   claim Decision 03 makes about the probe's design.
3. **Scrim's persona strip was cut into three.** `scrim-personas.png` was 11520×2160 — three
   persona cards laid end to end, illegible at any column width. Cropped into
   `scrim-persona-{carmen,stuart,tiffany}.png` (2400×1350 each) and pulled out of `.artifact-grid`
   into a new one-per-row `.persona-stack`, so each card renders ~1066px wide instead of ~377px.
   Each figure got its own caption naming what that persona is load-bearing for. The original
   strip is left in the repo, now unreferenced.
   - **Known mismatch, left alone by Kelly's call:** the image card reads "43 | House Wife" while
     the site copy says "43, recreational player" — and the image's own background paragraph says
     "35-year-old," so the source artifact contradicts itself. The copy stays as-is; the alt text
     describes the card without restating the disputed label.
4. **First clickable evidence on the site.** Figma prototype links added to Scrim and Health U
   meta strips as a new `Prototype` row, styled vermilion via a new `.case-meta-strip dd a` rule.
   Both were verified to load without a Figma login (checked in a logged-out browser). This
   closes the oldest item in the July audit — "zero clickable evidence."

---

## 2026-08-28 (later) — home page: city, graduation, PW tag

Ahead of a SCADask Research Assistant interview, Kelly confirmed two more facts and both are now
in the copy (`content-home.md` updated first, then `index.html`, per the copy rule):

1. **City = Savannah.** Hero sub-line now reads "SCAD UX Design · Savannah." Resolved the
   `[Kelly: city, if you want one]` note that lived there.
2. **Graduation = May 2028.** About's `Now` row now reads "SCAD, UX Design — graduating May
   2028." Resolved the `[Kelly: year if you want, otherwise leave it]` note. Degree type wasn't
   given, so it isn't named — "graduating" only, nothing invented.
3. **Performing Wellness's home-row tag rewritten** to surface method instead of team size —
   "Research · Team of 4, interviews & book design" → "Research · 40 interviews, cultural
   probes, 27-spread client book." Also backfilled into `content-home.md`, which previously
   flagged this row as undocumented.
4. **Still open, deprioritized by Kelly:** Performing Wellness's professor name and exact month
   range (meta strip) — not worth chasing before the interview.

---

## 2026-08-28 — grades, client status, and a full stats audit

Four things Kelly confirmed this round:

1. **Scrim and Health U both got an A**, professor praised the app and the features. Written into
   each `07 Outcome` — different sentences per case, not a copy-paste. Neither case names *which*
   features got singled out (Kelly didn't say), so both sections carry a `.inline-note` asking —
   naming them would be a stronger sentence than the general one there now.
2. **Performing Wellness had no real external client** — "client" is this course's name for the
   deliverable format, not a company that hired the team. Written into `01 Context` and `07
   Outcome`; the "no client adopted a recommendation" line that was already there turned out to
   be exactly right and didn't need to change.
3. **Scrim's four unsourced statistics didn't hold up.** Checked each one against a web search:
   three had no findable source, and the "almost half don't work out because they'd be alone"
   figure ran opposite to what the one relevant survey (AARP, 2018) actually found — 70% of
   exercisers there said they *prefer* working out solo. The "800 Instagram followers" quote
   didn't turn up anywhere either. Replaced all four with verified, cited figures (CDC/NHIS 2024,
   Cigna's 2020 Loneliness Index, AARP 2018) and folded the quote into the case's own narration
   instead of attributing it to an unverifiable interviewee. Source-first: `content-scrim.md` was
   updated before `scrim/index.html`, per the copy rule. Full before/after and sourcing are in
   `docs/NEEDS_MY_VERIFICATION.md` #7.
4. **Performing Wellness's statistics were checked too, but kept** — they're baked into
   `pw-secondary-research.png`, the actual book spread displayed on the page, and the book itself
   cites no institution for any of them. Changing the numbers would put the copy at odds with the
   image sitting right next to it, so they stayed. Softened "Existing research told us" to "the
   secondary research the team compiled," added three real figures from the same spread that
   weren't being used (81% prefer honest content, 74% value transparency, 70% say breaks help),
   and corrected one generation mismatch — "73% would pay more for sustainable products" is a
   Nielsen 2015 *Millennials* figure, not Gen Z; now labeled correctly.

Also: the persona-illustration question (AI-art faces vs. type-only vs. licensed stock) — Kelly's
call was to leave the current illustration as-is for now. No site change from that one.

---

## Priority 1 — things the live site is currently missing or showing broken

### Asah's `06 How it works` is now filled in from real code — a few things worth knowing

The four placeholders in this section (RAG data/retrieval, what "supervision" means technically,
what happens when an agent is wrong, backend stack) are now written from the actual repos —
`JiwonLee06/Amazon-Hackathon` (the hackathon build) and your local clone of `hwiOh-afk/New_Asah`
(the current one). Nothing left to fill in there, but two things to check:

1. **I also softened the ownership language** in `02 My role` and the meta strip (`My role` /
   `Tools` rows) — from "I owned the backend and RAG architecture" to "backend and knowledge
   layer, built alongside a teammate, can't cleanly separate whose lines were whose." This was
   based on what you told me directly ("we did it together, I don't know exactly what was mine
   vs. my friend's, both AI-assisted") plus a code comment in `researchApi.ts` that names a
   teammate ("lee") as the owner of the Research backend. **Read both sections and confirm this
   reads right** — I erred toward defensible-under-interview-questions over impressive-sounding.
2. **The section is honest about a gap**: it says the multi-agent verification loop implied by
   "Asah supervises agents" isn't actually built yet — the `uncertain` status exists in the type,
   but nothing assigns it automatically today. If that's changed since, update the paragraph
   under "What isn't built yet."
3. **Corrected a real factual gap you flagged**: `01 Context & problem` now describes what the
   hackathon version actually did (idea viability scoring, contract/legal-document risk scanning,
   a roadmap of next steps) instead of leaving it vague. `03 Research` got a fourth finding —
   founders not knowing what to do once a business is actually running, from secondary research
   (reports/founder accounts, not primary interviews — confirmed this doesn't conflict with the
   "no primary research with founders" line already there). New **Decision 02, "The roadmap
   became a behavior, not a screen"** — the hackathon's static roadmap checklist didn't survive
   the pivot, but per what you told me, the instinct did: it's now the agents planning against a
   founder's goals and surfacing what's next, instead of a fixed checklist. **Read Decision 02
   and confirm that's an accurate description of what the agents actually do** — I wrote it from
   your one-line description, not from seeing the current planning behavior directly.
4. The Decision 01 before/after is **resolved** as of 2026-08-28 — you exported the hackathon home
   screen, it's saved at `assets/images/asah/asah-old-home.png`, and it's live in Decision 01 at
   phone width. Rather than showing the new home a second time beside it, the caption points back
   to the hero at the top of the page as the "after," which keeps the same image from appearing
   twice on one page.

### 2026-08-28 — Asah was restructured (see `../docs/ASAH_CONTENT_PLAN.md`)

The editorial pass in that plan is now applied. Source of record is `../content-asah.md` (v3);
the HTML follows it. What changed on the page:

- **Prose 3,219 → ~2,600 words.** The pivot is told once (Decision 01) instead of four times;
  `06 How it works` went 769 → ~430 words; `04 Goal` is one question instead of three paragraphs.
- **Evidence moved next to the claim it backs.** Manage Team → Decision 03, Agent Hub → Decision 04,
  Office → Reflection (beside "what I'd do differently," where it argues for the self-criticism
  instead of against the caption it used to carry). `07 The design` went 6 screens → 3, and every
  caption was rewritten so it says something the body copy doesn't.
- **Two images resolved.** `asah-old-home.png` is in place (you exported it) and live in Decision 01
  at phone width. `asah-system-diagram.png` was drawn for this pass and is live in `06`.
- **Four `[Kelly: …]` notes closed** — the failure-rate figure and the competitor names were already
  in `content-asah.md` and had just drifted out of the HTML, so they were restored rather than asked
  for again; the "founders already pay for this" paragraph was deleted on your call; the old-home
  image note is moot now the image exists.
- **`asah-agent-detail.png` was recaptioned.** It's the marketplace *listing* (price, rating,
  reviews) — not the trait profile its old caption promised. The real trait radar is a different
  screen; see the table below.

Two things still open on Asah, both images:

| Capture this | Where it goes | How |
|---|---|---|
| `assets/images/asah/asah-agent-radar.png` | Decision 04, under the hiring grid | Run the app, Agent Hub → **View Details** on any agent. The panel that opens has the five-axis radar (Domain Expertise / Autonomy Level / Human Interaction / Data Dependency / Reasoning Complexity) beside the agent's quote. 2880×2048 like the others. **The figure is already written and commented out** — save the file and delete the two comment lines around it. |
| `assets/images/asah/asah-research-report.png` | `06 How it works`, after the stack paragraph | Harder: needs the Research FastAPI backend running *and* a real report run, which costs money per run. Verified this can't be captured from the frontend alone. Same deal — figure written and commented out. |

Still open:
- **2026-08-27 re-check:** pulled `hwiOh-afk/New_Asah` again (now at commit `a0200a6`, a large
  update — real Email/Research/SDR agent pages, a rewritten Manage Team/Office, `AgentRuntime`
  with real backends). Spot-checked every claim in `06 How it works` against the new code:
  `ok`/`uncertain`/`error` status, `high`/`medium`/`low`/`unverified` confidence labels,
  cancelable requests, and the RAG/pgvector status (`BACKEND_PLAN.md` still has it at "Phase
  1.5/2, not started" — `DATA_BACKEND` still defaults to `'local'`). **All of it still holds** —
  no text changes needed there.
- Also from that pass: the three broken/dummy Asah screenshots the audit flagged (hero's
  triplicated example prompt, Manage Team's blank fields, Office's identical department stats)
  turned out to already be fixed upstream. Re-captured all 7 Asah screenshots from the live
  local build (logged in via its own dev demo account, no code touched — confirmed clean
  `git status` before and after) at the same 2880×2048 the old ones were. Same filenames, so no
  HTML changes beyond the three whose pixel dimensions changed
  (`asah-manage-team.png`/`asah-calendar.png`/`asah-dashboard.png`, now 2048 tall instead of
  2212/2212/2652 — `width`/`height` attributes updated to match) and the hero caption (rewritten
  to match the new screen's actual text). See `docs/NEEDS_MY_VERIFICATION.md` #3 for the full
  before/after.

### Scrim's Outcome section was half-empty — now partly reconstructed

`scrim/index.html`, section `07 Outcome`. The before/after image captions already said what
testers hit (join state read as too quiet) and what changed (an unmistakable *Joined* state) —
that's now written into the prose instead of sitting in two blank paragraphs. Confirm it reads
right, and still tell me:
1. Was there a second testing round between midterm and final — what came out of it?
2. How did the final critique go — professor feedback, class reaction, anything worth a reviewer
   seeing? (The project ran March–May 2026; it's August now, so this has almost certainly already
   happened.)

**2026-08-27 correction:** the Before/After pair here was actually the same screen's pre-tap and
post-tap states (Join Event → Joined), not the real too-quiet confirmation screen the testers
saw — that screen was never exported. Recaptioned honestly ("before the tap" / "after the tap")
instead of claiming it shows the fix in isolation, and left an `.inline-note` asking for the real
pre-fix screen from Figma history if you want a true before/after. See
`docs/NEEDS_MY_VERIFICATION.md` #4.

### Scrim personas — restored to match `content-scrim.md` and the final deck

`scrim/index.html` 03 Research had drifted to placeholder names (Jessica/Eric/Rosie) that never
matched `content-scrim.md` (which already had Calming Carmen/Striking Stuart/Tiffany Tennis) or
the persona card image. Restored from the source doc — 8 spots across Research, Goal, Decisions,
and Reflection. One thing `content-scrim.md` has that the case study doesn't: **a Goal section**
(`04 Goal`) isn't in the source doc at all — it was written into the HTML directly at some point.
Worth adding to `content-scrim.md` so the two stay in sync, or confirming the HTML version is
fine as the source of record for that one section.

### Five missing images

Each of these is referenced in the HTML but the file has never existed in the repo. **All five
are commented out**, so nothing renders broken on the live site (verified — the site currently
loads with zero image 404s). Save each one at the **exact path** below, then uncomment the
matching `<figure>`; the restore instructions sit right next to each one in the HTML.

| Save as this exact path | Where it's used |
|---|---|
| `assets/images/asah/asah-agent-radar.png` | Asah, Decision 04 — the trait-radar panel behind "View Details" in the Agent Hub. See the 2026-08-28 Asah entry above for how to capture it. |
| `assets/images/asah/asah-research-report.png` | Asah, section 06 How it works — a report card showing confidence labels and folded citations. Needs the Research backend running and a paid report run. |
| `assets/images/health-u/healthu-appointment-autofill.png` | Health U, Decision 01 |
| `assets/images/scrim/scrim-onboarding-1.png` | Scrim, section 06 The design. **The six live screens there are now numbered 01–06** (they used to start at 03, which read as a gap). When you restore these two, renumber the live six back to 03–08. |
| `assets/images/scrim/scrim-onboarding-2.png` | Scrim, section 06 The design — same renumbering note as above. |

### Two home-page images that were rendering as placeholder text

Both were **visible to visitors** and have been removed rather than left as empty boxes.
Restore instructions are in an HTML comment at each spot in `index.html`:

| Save as this exact path | Where it's used |
|---|---|
| ~~`assets/images/seunghee-portrait.jpg`~~ | **Resolved 2026-12-21** — Kelly's photo (cafe booth, cropped 4:5, 800×1000). On the home About grid (`is-copy-only` removed) and the `/about/` hero, right of the name. |
| ~~`assets/images/about/knitting.jpg`~~ | **Resolved 2026-12-19** — three crochet photos (`assets/images/about/crochet-*.jpg`) are on `/about/`, section 03. It's crochet, not knitting; the copy now says "I crochet". |
| ~~`assets/playground/`~~ | **Resolved 2026-12-19** — PAWSE and Sneaky Cactus now have pages with their media. |
| ~~`assets/images/parents-gpt/`~~ | **Resolved 2026-08-28 — no longer needed.** The Parents' GPT teaser it belonged to is gone; the project shipped and became the full case at `/todays-stock/`, which deliberately has no images (see `CLAUDE.md`). |

### The Rhino playground card has nothing behind it

`index.html`, Playground card 03. It used to be `<a href="#playground">` — a link back to the
section the visitor was already in. It's now a non-interactive card reading "Gallery — coming
soon." To make it real: add the Rhino renders and the lightbox, then restore the anchor.

---

## Priority 2 — things I wrote as an inference, need your confirmation

All three case studies now have a `Goal` section (new, inspired by Nika's template — the idea is
to state the bar the project had to clear *before* showing the solution). None of the three had
an explicit stated goal anywhere in the original copy, so I reconstructed each one from what was
already implied elsewhere in your writing. **Please read these and either confirm they're right,
or rewrite them in your own words** — they're a reasonable inference, not something you told me
directly, and Goal is exactly the kind of section where being wrong is worse than leaving blank.

- **`asah/index.html`, section `04 Goal`** — built from the pivot logic in Decision 01 and the
  "beginner-friendly" thread through the rest of the page.
- **`health-u/index.html`, section `04 Goal`** — built from the "does this make her day easier,
  or harder?" line in Research and the three design principles in 06 The design.
- **`scrim/index.html`, section `04 Goal`** — built from "make the meeting part frictionless" and
  the specific constraints in Decisions 01-03 (three-input onboarding, no dead-end screens).

Two more confirmations, both in meta strips (new `Status` row on Health U and Scrim):

- **`health-u/index.html`** — I wrote "design and demo only, never built." Confirm nothing was
  prototyped or built beyond the Figma designs.
- **`scrim/index.html`** — I left this vague ("Course project") on purpose. Your own copy in
  My role says "...hi-fi prototype, most of the build" — I can't tell from that whether "build"
  means an actual coded app or a hi-fi Figma prototype. Tell me which and I'll write the real line.

**2026-08-27, new:** `performing-wellness/index.html` section `6b` — you confirmed the study's
scope stopped at three rings (Features/Benefits/Emotions) and never defined the diagram
template's fourth ring (Sensory Cues), since this was a research-methods course, not a
product-design one. I wrote that framing into the copy directly. **Read it and confirm the
wording is right** — specifically whether "out of scope" is the accurate framing versus
something closer to "didn't get to it." If it's the latter, tell me and I'll adjust.

---

## New: Performing Wellness (Case 04) — added this session

Fourth case study, `performing-wellness/index.html` — the IDUS 215 research project (team of
4: Bailee, Diana, Chanhwi, Kelly), delivered as a 27-spread client book. Built from the client
book PDF, the research proposal doc, and screenshots Kelly sent from the class Miro board
(the board itself is a shared class board and wasn't otherwise readable). Home page now links
it as work row 04; Parents' GPT moved to 05.

### Three images referenced in the markup but not yet saved — currently commented out

Same pattern as the four broken-image entries above, except these were caught *before* going
live, because the source images arrived as inline chat screenshots, not files — there was
nothing to save them from. Save each at the exact path and uncomment the matching `<figure>`
(each one is right above its own `[Kelly: …]` note in the HTML):

| Save as this exact path | Where it's used | Source |
|---|---|---|
| `assets/images/performing-wellness/pw-affinity-wall.png` | Section `6a`, after "seven named themes" | The "Private Wellness" affinity-wall screenshot you sent |
| `assets/images/performing-wellness/pw-probe-plan.png` | Decision 03, "Post vs. Reality" | The "Cultural Probe Plan" doc screenshot you sent |
| `assets/images/performing-wellness/pw-early-direction.png` | Section `01`, the pivot paragraph | The "Green Generation, Grey Choices" sustainability infographic (your team's pre-pivot direction) |

### Open questions, in priority order

1. **Timeline** (meta strip) — I used "Summer Quarter 2026" from the Miro board's own title
   (`2026-SQ IDUS215 M/W`). Confirm the actual month range, the way Scrim names "Mar – May."
2. **Professor's name** (meta strip, Context row) — Scrim names one (Prof. Baker) and this page
   reads thinner without an equivalent.
3. **Recruiting numbers** (`02 My role`) — roughly how many people did you reach out to, to land
   the full pool? Did anything go wrong — no-shows, a skewed first wave?
4. **Probe compliance** (Decision 03) — you ran "Post vs. Reality" over 24 hours per participant.
   How many usable Frame A/B pairs actually came back, out of how many asked?
5. **Real client or course framing?** (`07 Outcome`) — the book is written as if there's a real
   audience. Was there an actual external client, or is "client" a course device?
6. **How the final crit went** (`07 Outcome`) — professor feedback, class response, anything a
   reviewer would want to see.
7. **Attribution on Decisions 02/03** — I wrote these as team-level decisions since I don't know
   who specifically wrote the discussion guide or proposed the "Post vs. Reality" probe. If you
   personally proposed the probe or wrote either quoted interview question, say so and I'll
   attribute it to you directly instead of the team.

---

## Priority 3 — nice to have, would make the strongest sections stronger

- **Asah** — a real number/source for the startup failure-rate stat in Research (a specific figure
  lands harder than "most startups fail because of operations, not the idea").
- **Asah** — name 2-3 real competitor products instead of "existing tools," in Research — and while
  you're there, a real example of what founders pay for this today (a tool, a hire, an outsourced
  service) would back up the new "founders already pay for this" line in `01 Context & problem`.
- **Asah** — one line of test/feedback result for the hero snapshot outcome blurb, if you have any.
- **Asah** — a personal reason this problem stuck (new prompt in `09 Reflection`, "Why this
  problem") — this is the one thing missing that turns "we built an AI tool" into a story an
  interviewer remembers. Skip it if there genuinely isn't one beyond the hackathon.
- **Asah** — show it to 3-5 real founders and write down one thing that changed because of it.
  This is the single item the source article calls the real differentiator — a test-and-iterate
  loop, even informal, over "friends said it looked good."
- **All three** — once any of these has real usage, the qualitative Goal/Impact language should
  get replaced with an actual measurable bar (activation rate, retention, completion rate, etc.).

---

## New: Today's Stock (Case 05) — added 2026-08-28

Replaced the disabled "Parents' GPT" placeholder row. Copy source: `../content-todays-stock.md`
(drafted from the project repo `github.com/chuseungh2/todays-stock`, including the preserved
v1.3 build package). No images — that's a decision the page argues for, not a gap; don't fill it.

### Open questions, in priority order

1. **Your own repo's docs now contradict this page, and the page is right.**
   `User_Testing_Evidence.md` and `Post_Mortem.md` both stop at v1.2 and describe the price-band
   request as unresolved. You confirmed the final KakaoTalk feedback is **v1.3's** — meaning the
   vocabulary reframing was tested and it worked. The repo is public and currently undersells its
   own ending. Worth correcting there too.

2. **Class name, professor, and start date** for the meta strip. Right now `Context` reads
   "AI 201, Project 3" and `Timeline` falls back to "Through May 2026".

3. ~~**Grade or evaluation** for `07 Outcome`.~~ **Closed 2026-08-28 — no grades on the site.**
   Kelly's call: a grade frames the work as an assignment done for a mark rather than a project,
   and every case's meta strip already says it was coursework. Scrim's "finished with an A" line
   was removed at the same time; what a critique actually singled out still belongs there, the
   mark doesn't. Don't reopen this for any case.

4. **The third conversation starter** names one of your mom's real holdings in the shipped GPT;
   the page shows `[종목]` instead, per the privacy call. Confirm, or give a phrasing you prefer.

5. **A public version of the GPT with her holdings removed**, so the case can link something a
   reviewer can actually use. This is the one thing that would give an image-less case a live
   demo. Build task on your side.

6. **Two re-interview quotes** in your research notes are marked paraphrased rather than verbatim.
   They are deliberately not quoted anywhere on the page. Exact wording would strengthen `03`.

7. **One transcription call:** her message reads 브리핑해주큰 in the screenshot; the repo
   transcribes it 브리핑해주는. The page currently uses the repo's version. Your research doc's own
   rule says preserve awkward phrasing as-is — say which you want.

### Privacy decisions already applied (don't undo these)

- Her specific holdings and the exact purchase price are **out** of the case entirely.
- Her phone photo and the raw KakaoTalk screenshots are **not used**. Her quotes are typeset —
  English translation as the quote, Korean original beneath it as provenance.
- The Marketing Minute video is **removed from the portfolio** (it's still in the repo).

---

## Structural note (for me, not you)

The 8-section shape all four case studies share, why it's that shape, and when a page is allowed
to deviate from it (Asah's 9th section, Performing Wellness's lettered `06`) now live in
**`docs/case-study-structure.md`** — read that before adding or restructuring a case study.
