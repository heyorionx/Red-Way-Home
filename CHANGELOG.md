# Red's Way Home: Changelog

Newest first. Version shows at the bottom left in dev mode (?dev). Needs commit = yes means test it, then commit and push.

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
- Win-screen stars and trophies spacing
- Normal lose phrases should be 4+ words in the test file
- Layout fixes: round gold-rimmed return button, Boss Part 3 icons and buttons
- "Next part" button on the normal lose card is a different size from Try again
- Compare order and Close buttons (made in code)
