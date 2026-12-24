# Bin There, Count That

A free daily warehouse workout for your phone. Three short puzzles a day, no ads, no accounts, no tracking. Set in a walnut, brass and leather workshop with a 3D robot and a 3D rack you can turn.

**Play:** https://markfourman.github.io/bin-there-count-that/ (works once the steps under "Publish it" are done)

## How to play

Everyone gets the same three puzzles each day. Each is worth 100 points.

1. **Forecast.** See 12 weeks of sales, one clue and the Bot's forecast. Move the slider, or trust the Bot. The Bot can't see the clue.
2. **Count.** Count the cases and loose units. Then compare with the system, decide whether to accept the gap or investigate, and find what went wrong.
3. **Solve.** Fill the empty box in a tiny spreadsheet. The formula is always shown, and nobody types Excel formulas.

Weekends don't break your streak.

## What it teaches

- When to change a forecast and when to leave it alone
- How to read a gap between a count and a record: missed picks, missed deliveries, double entries, swapped digits, cases typed as units, stock in the wrong bin
- 20 materials management formulas, from days of supply to EOQ, MRP and critical ratio
- **CPIM mode:** short workplace stories with three linked questions each

It also has unlimited practice, a weak-spots list, a formula sheet and personal stats.

## Publish it on GitHub Pages

1. On GitHub, tap **+**, then **New repository**. Name it `bin-there-count-that` and make it **Public**.
2. Choose **Add file**, then **Upload files**. Add `index.html` and `README.md`, then **Commit changes**.
3. Open **Settings**, then **Pages**.
4. Under **Branch**, choose `main` and `/ (root)`, then **Save**.
5. Wait a few minutes, then open the Play link above.

If you use another repository name, change `SITE_URL` near the top of the app code in `index.html`, and the Play link here.

## Open the CPIM cases to players

The first 10 cases (30 questions) are drafts. Players can't see them in the app until they're approved.

1. Open the app with `?review=1` at the end of the address. You can also tap the version number in Settings five times.
2. Check each question against its source. Nine questions still need a source for all or part of the answer, and they say so.
3. Tap **Approve**. A case opens when all three of its questions are approved. At this point it's open on your device only.
4. Tap **Copy approvals**. In `index.html`, find the line that starts with `const APPROVED` and replace it with what you copied. Commit the change.

Draft questions are hidden in the app, but anyone who reads the code in this public repository can find them.

A link such as `?case=3` opens one approved case, so you can challenge a friend.

## Good to know

- Everything is in one file, `index.html`. The live 3D uses [three.js](https://threejs.org) 0.160.0 (MIT License), loaded from cdn.jsdelivr.net. If it can't load, for example with no connection, the game shows pictures and a flat rack instead and plays the same.
- Slow phones get a still front page automatically. **Settings > Less motion** also stops the movement.
- Stats are saved in your browser only. Clearing browser data erases them.
- The day changes at midnight on your own phone.
- The puzzles come from the date and `GEN_VERSION`. Changing how puzzles are made would change past days too, so follow the note at the top of the puzzle engine first.
- All products and numbers are made up. The clue sizes, tolerances and log entries are game design, not real company figures.

## What changed in version 2.1

- On computers and wide tablets, the menu sits on the left and each screen uses the full width, so there's much less scrolling. The layout adjusts as you resize the window. Phones keep the stacked layout.

## What changed in version 2.0

- New look: wood, metal and leather surfaces, a 3D front page, a 3D counting rack and solid chart blocks, in light and dark.
- Fixed: the formula builder accepted an answer that left out a box when that box was 0.
- Fixed: a seasonal forecast question could say 50 spaces aren't enough for a forecast of 50.
- Fixed: an order-size question could offer half a unit, such as 37.5.
- Fixed: opening an old puzzle link on a new day could skip the forecast result.
- Fixed: a page left open past midnight could start yesterday's puzzles.
- Fixed: damaged saved data was reported as "saving is blocked". The game now starts fresh and keeps a copy of the damaged data.
- Fixed: some screens could sit under the notch on newer phones.

Saved stats from version 1.0 carry over.

## Further reading

Chapman, S. N., Gatewood, A. K., Arnold, J. R. T., & Clive, L. M. (2023). *Introduction to materials management* (9th ed.). Pearson.

No textbook content is included in this project. Page numbers in the app only point to where a topic is covered.

CPIM mode is an independent study tool. It is not affiliated with or endorsed by ASCM.

The heading font is Barlow Condensed by The Barlow Project Authors, used under the SIL Open Font License 1.1.

## More from Mark

- [Design Modularity Slider](https://markfourman.github.io/design-modularity-slider/)
- [Cargo Voyage](https://markfourman.github.io/cargo-voyage/)
- [Canada Free Trade Map](https://markfourman.github.io/canada-fta-map/)
