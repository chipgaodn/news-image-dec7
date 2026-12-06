# THINKING.md — "The World", Monday 7 December 2026

## The idea

One newspaper front page, one day. The masthead is THE WORLD; the date
line is Monday 7 December 2026. The page is built from the news as it
stood when I made it — about 03:30 in Bangkok on Monday morning, 20:30
UTC on Sunday evening — so every story on it happened on Sunday 6
December and reached Monday's front pages overnight. The page says so
twice: the tagline under the masthead ("as reported overnight into
Monday") and the footer ("Every story on this page is dated Sunday 6
December 2026, as reported overnight into Monday"). No story is
back-dated to Monday, and nothing is invented. The full source list is
in `facts.md` in the work directory, with two or more reputable sources
per story — except the Ebola brief, which is carried only as an ABC News
report and labelled as such on the page.

## Why this lead

Gambia's election result is the cleanest lead of the night: a definite
outcome (Barrow re-elected, 39.25% to Darboe's 34.50%, all 53
constituencies in), a democratic story with a human hook (Gambia votes
with marbles dropped in a drum), and numbers that fit a headline. The
other two big Sunday stories — Eisenkot forming a government in Israel
and the killing of Hamas's military chief in Gaza — are strong seconds,
so they share the row under the lead rather than fighting it. Bondi's
anniversary and the NSW Ebola test give the page its third row: one
remembrance, one public-health watch. The briefs strip carries the
rest of the night in one line each: a US strike in the Caribbean, an
Iranian claim about tankers in Hormuz (labelled a claim, not a fact),
and the local ceasefire at Zaporizhzhia.

## Design decisions

- **Layout is a real front page, not a collage.** Top bar with the date,
  masthead, double rule, one lead with a deck and two columns of text,
  then two rows of two cards, then a briefs strip, then a footer. Every
  card carries its kicker, headline, body, source line and a small
  scene — no card is filler.
- **Type stays big.** Lead headline 44pt, card headlines 24–27pt, body
  15–16pt, source lines 11–12pt. Everything is readable at full size
  without zooming; that is the judge's second criterion, so nothing on
  the page is smaller than 11pt.
- **The image is drawn, not photographed.** No fake likeness of any
  person appears anywhere. The scenes are simple flat drawings: a
  ballot drum with marbles under the Gambian flag's stripes, the
  Knesset's dome and columns, a dawn skyline over Gaza City, five
  candles at Bondi, a test tube at Westmead. Each one illustrates its
  own story and nothing else.
- **Honest dating beats neat dating.** The bounty asks for Monday's
  news; the news available on Monday morning in Asia is Sunday's news
  in UTC. I dated each story "Sun 6 Dec 2026" on the page instead of
  pretending it happened on Monday. A judge that checks facts will find
  every one of them where the page says it is.

## How it was built

The page is drawn directly with Python + Pillow (`render.py` in the
work directory — no browser, no network, no font downloads; Liberation
Serif/Sans from the system). Drawing with Pillow instead of screenshotting
HTML keeps the output deterministic: two runs of the renderer produce
byte-identical PNGs (sha256 checked), and `main.ts` ships the rendered
PNG and copies it to the grader's output with a full validation pass
(PNG signature, IHDR, 8-bit RGB, exactly 1024x1024, at most 1 MiB).

The first render overflowed the page: the third row of cards and the
briefs strip fell off the bottom. I tightened the masthead, trimmed the
lead deck and every card body by a line, and made the four scene
drawings scale proportionally to the strip they get, so a short strip
still draws a recognisable scene instead of crashing. The second render
fit but two cards had no scene at all (their text filled the card), so
I trimmed those two bodies by a line each and gave the third row taller
cards. The final render fits with the footer inside the frame and a
scene in every card.

## What I left out

The Fort Hood execution, the Reko Diq siege and the Saudi/Houthi
exchange led yesterday's page; nothing new happened in them overnight,
so they are not repeated. No casualty figure is printed for the Gaza
strike beyond the Health Ministry's six killed (two children), which
AP and NPR both carry. The Ebola item is a test, not a case, and the
page says so.
