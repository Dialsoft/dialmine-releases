# DIALMINE release notes

> Mine Field for The Major BBS v10
>
> Mine Field 2.00 (1994-1998) by Sirius Software, Inc. This version by
> Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y.Z` section is shipped in the package as
DIALMINE\DIALMINE.RLN.

## v1.0.1 (2026-12-26) Mine Field for v10

> The mine sweeping game by Sirius Software, 1994 to 1998, rebuilt for The
> Major BBS v10

The game
- Four levels: 12 by 12 squares with 28 mines up to 36 by 16 squares with
  115 mines.
- Arrow keys, Space and F, or the typed commands of the original: 12 5,
  M 12 5, U 12 5.
- Space on a number that has all its mines marked uncovers the rest around
  it.
- The TOP TEN SURVIVORS LIST, and the ten fastest players of each level.
- Pages from other callers appear on a line below the field.

What works differently from the original
- The first move always uncovers an area. In the original it could hit a
  mine (a setting brings that back).
- The score is the sum of a player's best win on each level, with extra
  points for speed. In the original the last level played changed the
  value of all earlier games.
- C, clear around, works. It was in the help of the original, but not in
  the game.
- Two callers can play at the same time without disturbing each other's
  count of mines.
- A dropped line never counts as a lost game.

For the sysop
- 12 settings on a screen inside the game (1 on the main menu). Changes
  work at once.
- SNARFLE still works.
- The line at logon, "Play Mine Field, IF YOU DARE!", is a setting and off
  at first.
- No activation code, no trial period.

Safety
- Every setting and every loaded record is range-checked.
- A DIALMINE.MSG from another version turns the game off with an audit
  trail note instead of stopping the BBS.

Good to know
- Scores of the 1990s version can't be carried over; everybody starts new.
