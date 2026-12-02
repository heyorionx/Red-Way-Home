# Red's Way Home: Changelog

Newest first. Version shows at the bottom left in dev mode (?dev). Needs commit = yes means test it, then commit and push.

## v0.3.5 (2026-12-02)
- Boss lose: fixed the real cause of the "jump". An older rule hid Red and the dragon while the lose animation started, so the run was happening invisibly and she only appeared at the dragon. Red now visibly runs across with her run frames, with the dragon standing in place, then the fall plays as before. The v0.3.4 slower run is kept.
- Only the boss lose run-in changed. No other cards, banners or buttons touched.
- Needs commit: yes.

## v0.3.4 (2026-12-02)
- Boss lose: Red's run toward the dragon is slower (about 1.1s instead of 0.6s) so the running frames are visible before she falls. Uses the existing run frames, no new art.
- If it still looks like a jump on your phone, the live site may be on an older version. Turn on dev mode (add ?dev to the link) and check the version label in the corner.
- Needs commit: yes.

## v0.3.3 (2026-12-02)
- Perfect run card: stars now have a clear gap below the "PERFECT RUN!" banner (they were touching it). Normal win ("YOU MADE IT!") already had space.
- Checked, no change needed: trophies do not touch Compare order; the "What was this list for?" screen stays hidden until its layout settles, so it does not visibly shift; the boss lose card is invisible while it sizes itself and then fades in, so no flicker; the round back button stays visible at the top of every result screen.
- Checked at part 3 (Play again, Fight the boss, Skip boss): all on clean rows, no thin vertical graphic.
- Known: on part 1 and 2 cards, "Next part" is a bigger button than "Play again". It uses different art, so matching it needs new button art.
- Needs commit: yes.

## v0.3.2 (2026-12-02)
- Dev mode now runs at real speed by default, so you see the animations as players do. Taps are paced about like a person (about 1 second each).
- Speed buttons: Real speed (default), Slow-mo (the old "Normal speed", which actually slowed animations to 60%) and Fast speed.
- Needs commit: yes.

## v0.3.1 (2026-12-02)
- Dev mode buttons now match what you asked for: Normal: Perfect win, Normal: Win (1-2 mistakes), Normal: Loss, Boss: Win, Boss: Win (1-2 mistakes), Boss: Loss. Each plays itself to the result card.
- Needs commit: yes.

## v0.3.0 (2026-12-02)
- Adds a version label (bottom left in dev mode).
- Dev mode on the live game. Open the link with `?dev` on the end (example: `https://heyorionx.github.io/Red-Way-Home/?dev`) to show the "Tests" tab. It has buttons that play a full run by themselves: Normal perfect, Normal win, Normal lose, Boss perfect, Boss lose, plus Reset and speed.
- The normal link has no test tab.
- Needs commit: yes.

## v0.2.0 (2026-12-02)
- Win and lose cards (normal and boss) are now full size and wider. They were shrunk to about 80%; they now fill the phone width.
- Cards start higher on the screen, so there is more room for the "Say it" and "What each word means" text.
- Larger text on the cards. The word list scrolls inside the card if it is long.
- Try again / Run / Play again / Next list buttons are bigger (about 135 x 33, up from about 93 x 23).
- Needs commit: yes, after you check the cards on your phone.

## v0.1.1 (2026-12-02): boss win
- Boss win: new 8-frame win animation (Red strikes, dragon reels and falls, dizzy stars, Red cheers). No crown on the dragon. Red walks up and the animation plays on the real dragon position.
- Needs commit: yes, after you test Boss win on your phone.

## v0.1.0 (2026-12-02): boss lose
- Boss lose: Red now glides smoothly toward the dragon after "Oops!" instead of skipping or snapping. Then the new 8-frame lose animation plays.
- Both characters stay visible during the glide.
- Needs commit: yes, after you test Boss lose on your phone.

## v0.0.1 (2026-12-02): normal lose
- Normal lose: new 10-frame lose animation, no screen zoom.
- Removed the jump between running, drawing and falling poses.
- Game now saves as one standalone HTML file (no artifact).

## Still open
- "Next part" and "Skip boss" buttons use different art from Play again / Next list (needs new matching button art)
- Not tested on a real iPhone: card sizes, animations, dev mode
