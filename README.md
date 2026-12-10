# Derivative Dojo (ride the secant)

An in-browser practice page for the limit definition of the derivative.
A bike rides along the graph of f: the **back wheel is at x**, the **front
wheel at x + h**, and the bike's frame *is* the secant segment, so its tilt is
the difference quotient [f(x+h) − f(x)] / h.

**Live:** https://professor-jeff.github.io/derivative-dojo/ (e.g. `#f=recip&a=2`)

## The page

- **Graph + bike.** Sliders for x (back wheel) and h (the horizontal gap
  between the wheels, i.e. the run, not the bike's length; can be negative). Buttons: park the back wheel at the problem's point, h ÷ 2,
  h × 2, *Shrink the bike* (h slides geometrically to 0.001), *Set h = 0*
  (the bike collapses: 0/0), and zoom in/out on the back wheel. Toggles for
  the rise/run legs, the extended secant, and the tangent (the answer, off by
  default).
- **The bike's tilt, right now.** The full difference quotient, general and
  with the current x and h plugged in, down to the number.
- **Shrinking-bike table.** h = ±1, ±0.5, ±0.1, ±0.01, ±0.001 and 0 at the
  current x; the row nearest the current h is highlighted.
- **Now do it by hand** (the problem f'(a)):
  1. *Feed the function* (drag and drop, or click a tile then a box; keyboard
     works too). (a) Drag positions into f(▢) − f(▢) over h: tiles a + h,
     a, h and a·h; wrong ones bounce with a reason (h is the gap, not a place;
     a·h is times, not plus; front vs. back wheel). When both are right the
     bike parks at x = a. (b) The rule is shown as f(🙂) = …🙂… ("🙂 is
     whatever you feed it, replaced everywhere, as one block"), and the student
     drags the value of f(a + h) from the right answer and the usual slips
     (1/a + h, 1/a + 1/h; a² + h², a + h²; √a + √h; …). A wrong pick shows why
     and a check with h = 1. Then the page shows both substitutions with the
     fed block highlighted. Students can swap 🙂 for another symbol
     (😺 🍕 🚲 ⭐ 🐸 🍩 📦); the choice is remembered in localStorage
     (`dd_emoji`) and used in the rule, the explanation and the feedback.
  2. *Plug in h = 0* shows the 0/0 and says why the h must cancel first.
  3. *Rewrite it so the h cancels.* The student types their simplified
     quotient (still in h). The page parses it (no `eval`), shows how it read
     it, and checks it numerically against the difference quotient at several
     h. Three outcomes: not equal (with the h where it fails), equal but still
     0/0 at h = 0 ("keep factoring"), or equal and defined at h = 0.
  4. *Let h → 0.* Checks the final number.
  - *Factoring hints* (one at a time), then *the worked solution* one line at
    a time with a reason under each line. In the cancel step the h's are
    struck through (`\cancel`, red slash).
- **Every h is purple** in all rendered math (and on the graph's run label and
  the h slider), so students can follow it to where it cancels. `colorH()` in
  `tex()` does this; it skips command names and `\text{…}`.

## Functions

| key | f | method | points a |
| --- | --- | --- | --- |
| `recip` | 1/x | common denominator | 2, 1, 3, 4 |
| `square` | x² | expand, factor h | 3, 1, 2, −1 |
| `sqrt` | √x | multiply by the conjugate | 4, 1, 9 |
| `cube` | x³ | expand, factor h | 1, 2, −1 |

Link to a problem: `…/#f=recip&a=2`. To add a function, add an entry to
`FNS` in `index.html` (f, df, domain, view, slider ranges, `tex`, hints,
worked `steps(a)`).

## Running and deploying

Static page: `index.html` only. Math is rendered with KaTeX from jsDelivr
(falls back to plain text if the CDN is unreachable). Locally:
`python3 -m http.server 8724` in this folder (also `derivative-dojo` in
profjeff's `.claude/launch.json`).

Deploy: commit and push to `main` (public repo `Professor-Jeff/derivative-dojo`,
Pages from main, /); GitHub Pages redeploys within about a minute.

## Not done yet

- Submit link / step log / grader like the KS Dojo.
- A graph of the difference quotient against h, showing the hole at h = 0.
