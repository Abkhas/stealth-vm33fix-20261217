# THE TURNING STACKS

[![make.fun](https://make.fun/badge/best-stealth-game-20261216-1200.svg)](https://make.fun/c/best-stealth-game-20261216-1200)
[![rank](https://make.fun/badge/best-stealth-game-20261216-1200/Abkhas/stealth-vm33fix-20261217/rank.svg)](https://make.fun/c/best-stealth-game-20261216-1200)
[![reward](https://make.fun/badge/best-stealth-game-20261216-1200/Abkhas/stealth-vm33fix-20261217/reward.svg)](https://make.fun/c/best-stealth-game-20261216-1200)

**The shelves turn, and the forecast is printed before they do.**
An amber cat steals the $1,080 First Folio from a revolving-stack
library where one teal quiet aisle is safe — for 2.6 more seconds.
SLIP IN 2.6 s down the quiet aisle (seen +0%, keep $1,080), WAIT A
TURN for the next aisle (toll −$44, Maud Vellum resets), or RING
THE RETURN BELL to pause the stacks for 6 s (seen +84%, noise 5,
every head turns). No free safe move, and the prices talk: waiting
tolls grow by the second, a folio seen in a cone loses $18/s of
value, and the bell that buys stillness spends silence.

Four librarians, each one silhouette, colour, hat and tool: Maud
Vellum (tall hat, keys jingle — heard, not seen — wary 76% losing
interest), Otto Fenn (flat cap, trolley, dozing, wakes in 0.8 s),
Priya Quill (gold scarf, catalogue cards, looks away in 1.4 s),
Silas Rook (cap, closing bell, turns in 1.4 s). The rail prices
every next move, the Stack Forecast prints when the shelves turn
and where the quiet aisle slides, dashed ghosts show the next
shelf positions, and peaking at 70–99% is a near miss: the watch
goes WARY, a ghost marks where Maud thinks you are, and hiding
behind the stacks cools her 76% to 18% in 6 s.

**384 levels (48 reading rooms × 8 stack turns), 1,152 medals, 20
kinds of cover, 16 librarian kinds** — every count summed from the
campaign data by `tools/verify.mjs`, which also runs a patience
bot (read forecast, wait in the aisle, slip behind stacks, never
dash) through **all 384 levels unseen**, worst peak 19.1%.

Play: WASD/arrows move, Shift dash, Space WAIT (toll grows), Q
throw a bookmark, F ring the bell, E lift the folio, R retry, N
next level after a grade. Serve the folder and open
`game/index.html` in a desktop browser; no network, no build.
Verify with `node tools/verify.mjs`; re-render screenshots with
`python3 tools/render-screenshots.py`. Screens: live near-miss
cover at level 164/384, behind-the-stacks recovery with ghost,
the stack almanac, graded UNSEEN S results. Sound (key jingle,
stack creak, return bell, near-miss hush) is synthesized, with
on-screen labels for silent play.
