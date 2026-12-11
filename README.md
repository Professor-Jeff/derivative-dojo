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
  Drag and drop throughout, or click a tile then a box (keyboard works too);
  the tiles sit above the boxes. Wrong drops bounce with a reason. Steps 2–3
  use x and h; the problem's point comes in at step 4. Steps appear one at a
  time (`reveal()`): each opens when the one before it is done (1 → 2 on
  the first feed, → 3 when both heights are in, → 4 when rise/run is built,
  → 5 at the plugged-in quotient, → 6 after *Plug in h = 0*, → 7 and the
  hints after keep-switch-flip, → 8 once the rewrite survives h = 0). Changing function starts over at 1.
  1. *Meet the machine.* The student drags something into f(▢): an emoji
     (🙂 🍕 🐸 📦 🚲), a number (3 and −2; 4 and 9 for √x) or x. The rule
     f(?) = 1/? fills every box with it ("whatever you feed it replaces every
     box, all of it at once, as one block"); a number also shows the output
     (f(−2) = −1/2, f(3) = 27, f(3) ≈ 1.7321 when rounded), and x gives back
     the original formula. Dragging another one in swaps it, so students see
     the same rule work for symbols, numbers and x. This primes the dragging
     used next and unlocks step 2. The last emoji fed is the placeholder in
     the later reminders and feedback (remembered in localStorage
     `dd_emoji`); numbers and x don't replace it.
  2. *Find the wheels.* A small fixed picture of the bike on the curve
     (`drawMini()`, framing in `MINI`) shows x and x + h on the axis and the
     run (h) and rise legs under the bike. The student drags a wheel **off
     that picture** (or off the big graph; click-then-click and Enter work
     too) into "▢ sits at x" and "▢ sits at x + h"; placed wheels grey out. The height part stays hidden until both wheels are in.
     Then a one-line
     reminder of the machine appears and the student drags each wheel's
     height into its row: f(x) and f(x + h), from tiles that include the
     usual slips (f(x) + h, f(h), f(x) + f(h)); wrong ones get a reason and a
     check with x = 1, h = 1. Reward on the graph: each height is carried
     across to the y-axis with a label (f(x) = 1/x, f(x+h) = 1/(x+h)) and the
     gap between them is marked on the axis.
  3. *Rise over run.* Drag into ▢ − ▢ over ▢: front height − back height over
     h. Back − front is refused (the sign flips); x, x + h are refused as
     rise or run with why. Reward: the graph's legs read "rise = f(x+h) − f(x)"
     and "run = h".
  4. *Plug in x = a.* Pick the quotient with every x replaced by a (slips: only
     the front x replaced, x + h → a, h replaced too). The bike parks at x = a.
  5. *Plug in h = 0* shows the 0/0 and says why the h must cancel first.
  6. *Keep, switch, flip.* The quotient is shown as (top) ÷ h/1; the student
     drags the top into **keep**, × into **switch** and 1/h into **flip**
     (distractors ÷, +, h, −h, each refused with why). Result:
     (top) × 1/h, with a note to look for an h on top to cancel the 1/h.
  7. *Rewrite it so the h cancels.* The student types their simplified
     quotient (still in h). The page parses it (no `eval`), shows how it read
     it, and checks it numerically against the difference quotient at several
     h. Three outcomes: not equal (with the h where it fails), equal but still
     0/0 at h = 0 ("keep factoring"), or equal and defined at h = 0.
  8. *Let h → 0.* Checks the final number.
  - *Factoring hints* (one at a time), then *the worked solution* one line at
    a time with a reason under each line. In the cancel step the h's are
    struck through (`\cancel`, red slash).
- **Every h is purple and every x pink** in all rendered math (and on the graph's run label and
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
