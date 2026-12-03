# Red's Way Home: Changelog

Newest first. Version shows at the bottom left in dev mode (?dev). Needs commit = yes means test it, then commit and push.

## v0.3.13 (needs commit = yes)
**Collection crown frame, sound icon fix, full verification pass (440x790, 440x956, 430x932, 390x844, 390x664, 360x640)**
- Collection: the new teal crown frame now wraps the tabs, the card grid and the hint box (`<style id="rccfr14">`, wrapper `.rcc-frame` built in `open()`). The art is 420x626, background removed (transparent corners), and the box keeps exactly that ratio, so it is never stretched: width = min(viewport - 24px, (100dvh - 150px) x 0.6711). Content sits inside the safe inner area (padding 25.7% top, 9.2% sides, 11% bottom of the frame width). Tabs and the hint box are inset 20px so they clear the corner flourishes. Boss pill art scales with the frame (`--arw` follows `--fw`).
- Collection cards: 106px tall, 10px name text (min 9px on small frames), "N steps" on its own line, nothing touches the card border. At 440 wide all 12 badges (3 rows x 4) and all 11 trophies show with no scrolling. Under 420px wide the grid switches to 3 columns and scrolls. The Boss tab keeps the red crown card, centred, with the purple Boss pill and dragon trophy.
- YOUR ORDER / confetti sweep: checked every state (normal perfect, win, lose; boss win, lose; quiz open and closed; cutscene; result cards). The green in-play YOUR ORDER list only shows while playing. After the "What was this list for?" quiz no YOUR ORDER and no confetti appear (frame-by-frame check, 0 hits). The unused `confetti()` effect is now switched off in code so it cannot come back.
- Boss entry layout shift (found after you pointed it out): right after Start now the boss screen reflowed once (stage jumped up about 50px, 6px more on small phones) because the "fit" step ran late. It happened only about 80 ms before the black cover lifted, so on a slower phone you could see it. The cover now runs that fit step first and only then fades out (`rcCover` calls `window.rcFitNow()`, exposed from `<script id="rcfit">`). Measured with a 6x slowed CPU: the jump now lands 170 to 430 ms before the fade starts, instead of 0 to 80 ms. Same fix helps Start the game and Skip.
- Boss entry: frame capture at 25 fps. Hub fades to black, the Boss Level Ahead card fades in and holds still (0 layout jump after it settles), Start now fades out to black and the boss round fades in. No clipping at 440x790.
- Pill-image text fit: checked answer cards (3 to 6 cards on 10 lists), quiz options, win / lose / boss result cards, Boss Level Ahead card, collection cards and hint box at 440x790, 440x956, 390x664. Text keeps its side padding and is vertically centred. Only change: the quiz line "Now pick the topic these steps belong to." now balances its wrap (`text-wrap: balance`) so it no longer leaves "to." alone.
- Sound icon fix: the Sound button's `aria-label` never changed after the first tap, so the Boss top bar kept the wrong art (and the label was wrong for screen readers). `rcSndSet()` now updates `aria-label` every time. Checked: muted on load shows the mute art and plays no sounds; unmuted shows the speaker; each tap swaps art, label and sound, and the saved setting matches.
- Skip the boss: after the Part 3 card appears (tested 0.1 s and 1.8 s later) tapping the ruby Skip the boss pill fades out and starts the next list in about 0.3 to 0.4 s.
- Regression pass (unchanged vs 0.3.12): stage ratio, hearts / score position, top icons 10-12px from the top and round, 5-6 card tray fully visible, power-up badges clear of YOUR ORDER, Star chip never opens the collection, potion popup fits, bottom-right version stamp, Boss purple / gold theme, stacked Run / Try again buttons, Part 3 Fight the boss / Try again / Skip the boss.
- Noted, not changed: on tall phones (440x956) the hearts and score sit above the forest stage instead of inside it. This is the same as 0.3.12.
- Files: index.html, CHANGELOG.md, version.json (0.3.13). Needs commit: yes.

## v0.3.12 (2026-12-03)
**Boss Mode win/lose card, navigation art and Part 3 buttons (latest build)**
- Boss DRAGON WINS / PERFECT RUN cards: buttons are now a centred vertical stack. Run (or the primary continue button) is larger on top, Try again is smaller underneath, with clear space above the bottom claw and gem. Nothing overflows sideways (`<style id="rcboss13">`; it also overrides the old fixed 160px width/min/max on `button[data-rcb]` inside boss result cards).
- Spacing: Compare order pill, Say it box and WHAT EACH WORD MEANS box keep equal left/right insets and balanced gaps. The card keeps about 14px more bottom margin (`rfit` avail) so the whole card, buttons and claw fit on screen.
- The title / progress line behind the dragon (`.uxname`, `.uxmeta`) fades out while a boss result card is open, so the smoke and header art no longer collide with it.
- Boss top bar uses the new purple back, pause, gear, sound and mute art (`rcnav13`). Old boss navigation backgrounds are replaced.
- Normal play: Next (list/part) on top and larger, Play again / Try again below (`rcord13`). Win-card button icons changed from the old green arrow to the new play icon (`ib` in the win card, classes `rcnext` / `rcagain`). The `artKey` bypass for `next part | skip boss | skip the boss | skip the boss, next list` stays. The in-play coral Next part / Skip bar (`.uxbarbtns`) is intentionally unchanged.
- Part 3 Skip the boss now uses the ruby Skip pill art (`--rcskip`, 34px / 28px compact).
- Crown teal frame: not applied anywhere yet, because I wasn't sure which card it was for.

**Earlier in this unreleased set**
**Part 3 and boss (added after the first v0.3.12 build)**
- Normal-play Part 3 win card: row 1 = Fight the boss (your new pill art, centred), row 2 = Try again (orange, left) + Skip the boss (green, right). Clear gaps above and below each row; nothing touches the frame or gem at 440x790, 390x664 and 360x640. Label changed from Play again / Skip boss. Selectors: `.ordbtns.rcb3`, `button.rcfightb` (art as background, aspect kept), `button.rcskipb`, `skp()` in rcn2js, `artKey()` bypass, style `rcboss12`.
- Collection: Boss tab now uses the purple Boss pill art (`button[data-ar="boss"]`, still only switches tabs, never launches). Dragon trophy replaced with the high-contrast art (RC_DRG d6). The yellow glow is gone from the static and selected card and only shows on hover / keyboard focus.
- "What was this list for?" now appears only after Part 3 of a 3-part list (Parts 1 and 2 go straight to Next part). Lists with no parts still ask at the end.
- Stale cache: if the server version.json is newer and you are on the main screen, the game reloads itself once (and still shows the tap-to-refresh bar anywhere else).
- Boss Level Ahead card scaled to 97%. Boss win/lose cards (DRAGON WINS / PERFECT RUN) now switch to compact spacing sooner, so the card grows from about 280px to about 340px wide at 440x790 with no clipping (art is scaled as one piece, not stretched).

**Win / summary card**
- New badge / trophy popup ("You earned"): now a small centred card on the body layer (not inside the scaled win card), with only a light dim behind it. It never covers the bottom-right version stamp, does not trap you (tap outside, tap the card, Escape, or it closes by itself after 6 s). Multi-line badge and trophy labels have 14-16px padding and wrap fully.
- Say it box: no longer covered or clipped; multi-line phrases show every line.
- Number bubble (2): about 14px more space under the Score row (8px on compact cards where the bubble is smaller).
- Compact cards (short phones such as 360x640): the 5-6 word list is no longer clipped. Compare order is 36px tall (same proportions), the badge button is 46px, and paddings/margins around Say it and WHAT EACH WORD MEANS are tighter. Gap above the buttons is 12px compact and 18px normal.
- After the "What was this list for?" quiz: YOUR ORDER no longer comes back, the confetti is gone, and the card shows about 1.4 s sooner (quiz pause 450 to 200 ms, Yes hold 1000 to 520 ms, lock 760 to 380 ms, card delay 1250 to 900 ms). "She made it!" unchanged.

**Buttons (normal play)**
- Play again / Try again = orange, Next list / Next part / Skip boss = green on every list and card. The coral/salmon pill is gone from win cards. Boss Mode keeps its purple theme (Fight the boss, Try again, Run).
- On roomy phones the two buttons stack and are larger (about 44px tall). On compact cards they stay side by side.
- Selectors touched: `.ordwin .ordbtns` (column, gap, margin); `.ordbtns button[data-ar]` (width follows height, so art is not stretched); `button.rcfightb`; `button.artlong:not(.rcfightb):not(.uxmenu):not([data-ar])` (new green pill, 176x44 / 112x30 compact); `.ordwin.rcres.rcmc .ordbtns`; `artKey()` in rcskinjs (win-card "Next part", "Skip boss", "Skip the boss, next list" no longer map to the coral art); `skp()` inline props (no forced wrap/flex); last-part label is now "Skip boss". In-play skip buttons (`.uxbarbtns`) stay coral on purpose (not on the win card).

**Top bar**
- Gear (Settings) and Sound now always sit on a full round backing, same as Back and How to play. The art is not redrawn. If the art ever fails to paint, the fallback is a round green (gear) or coral (sound) button with a gold ring and the icon.

**Collection / Boss / potions**
- Only the Badges chip opens the collection. The Star chip no longer navigates and gets no pressed effect.
- Collection: the Boss button / cards no longer launch Boss Mode (removed "Play this boss"). Boss is played only from the main screen.
- Hub boss icon and "Start the boss" now use the same blackout fade as Start game.
- Potion chip popup restored: a centred card with a light dim, fits 360px wide phones, closes with Got it or a tap outside.
- Boss potions: 2 potions (was 3 in the dev build and the old text), only with 0 wrong taps and a finish under 1:30, once every 24 hours. Rules text, How to play row, basket text and the boss result note all say this.

- Kept: version stamp, 0.43 stage with hearts/score inside, top icon offset, 5-6 card tray, quiz feedback, cutscene, win card art, 4-word lose phrase.
- Needs commit: yes (index.html, CHANGELOG.md). version.json unchanged.

## v0.3.11 (2026-12-02)
- Answer cards on phones: the game now fits all 5-6 cards without a half-cut row. It checks whether the cards fit and tightens in steps only if needed: (1) slightly less card padding and gap, (2) shorter empty answer slots under YOUR ORDER, (3) tighter gaps around the stage and bottom bar, a little less card padding, and narrower card side padding so long text wraps to fewer lines. Taller phones (e.g. 412x780, 440x735) keep roomy cards; at 390x664 a 5-card or 6-card list shows every card. On very short screens (about 360x640 or less) it falls back to a short scroll with the soft fade.
- Kept: version stamp, top icon offset, power-up spacing, stage 0.43 with hearts/score inside, quiz feedback, cutscene, win card word list, 4-word lose phrase.
- Needs commit: yes (index.html, CHANGELOG.md, version.json).

## v0.3.10 (2026-12-02)
- Top icons: same 10-12px offset from the top edge on the main screen, while playing, and on win/lose cards, on every phone height (short screens no longer get a smaller offset).
- Power-ups vs YOUR ORDER: space under the power-up badges raised to 16px (was 10px in v0.3.9), so they clear the first slot rows.
- "She made it!" cutscene: the finished YOUR ORDER list now stays visible under the stage while Red hugs Grandma (fades in), instead of a tall empty forest. It fades out as the PERFECT RUN! / YOU MADE IT! card appears. Stage, hug timing and card position unchanged (boss win unchanged).
- Version stamp: small "v0.3.10" label in the bottom-right corner on every screen (no ?dev needed), above the safe area, not clickable. The old dev-only bottom-left label was removed so there is one stamp.
- Checked: win card word list shows all items at 390x664, 6-card lists, quiz feedback, HUD fade and lose phrase untouched.
- Needs commit: yes (index.html, CHANGELOG.md, version.json).

## v0.3.9 (2026-12-02)
- Answer cards (phones): cards with 2-4 lines of text are shorter (about 15px less padding top and bottom, tighter line spacing), so a 3-line card is about 71-86px instead of 82-96px and 5-6 card lists fit more rows. Minimum card height 58px, gaps unchanged. The card area scrolls with a soft fade at the bottom and snaps to whole cards, so no card is left half cut off while scrolling. Works the same on iPhone and Android (plain CSS).
- Top icons (Back, How to play, Settings, Sound): moved down about 10px from the top edge on phones (6px on screens under 640px tall).
- Power-ups vs YOUR ORDER: about 10px more space between the power-up badges and the first rows of the list.
- Not changed: stage shape and size, win card, quiz feedback, cutscene, HUD fade, 4-word lose phrase.
- Needs commit: yes (index.html, CHANGELOG.md, version.json).

## v0.3.8 (2026-12-02)
- Win cards (PERFECT RUN! / YOU MADE IT!): "What each word means" no longer sits in a small box that scrolls inside itself. The card now scales a little smaller on phones (down to about 0.64) so every word shows at once. On tight screens (about 390x664) the list uses slightly smaller text and tighter lines, and the gaps around Compare order and Play again are trimmed. Stars, trophy, banner art and the Play again / Next list buttons are unchanged. A very long list (12 words) can still scroll inside its box as a last resort.
- Answer cards on iPhone (same change as the v0.3.7 entry above, checked again with 3, 5 and 12 step lists): tray keeps at least two full rows of cards.
- Stage height, character spacing, top-bar icons, quiz feedback, cutscene, HUD fade and the 4-word lose phrase are untouched.
- Needs commit: yes (index.html, CHANGELOG.md, version.json).

## v0.3.7 (2026-12-02)
- iPhone step cards: on phone-height screens the hearts and score now sit on top of the scene (they had their own row), the gap under the top bar is trimmed, and the answer tray is guaranteed room for two full rows of cards (60px tall, 5px gaps). At 390x664 (iPhone Safari with bars) you now see 4 full cards plus the hint and Skip/Next bar.
- On very short screens (under about 720px tall) the game screen scrolls up and down a little instead of squeezing the cards. The tray itself still scrolls for long lists.
- Kept: stage shape (width x 0.43), top-bar icons, quiz feedback, win cutscene and cards, HUD fade, lose phrase rule, all other screens.
- Needs commit: yes (index.html, CHANGELOG.md, version.json).

## v0.3.6 (2026-12-02)
- Quiz "What was this list for?": the "Not that one..." and "Yes!..." messages now sit inside the cream panel, above the bottom gold frame and gem, on phone sizes (more room reserved below the four buttons).
- Win cutscene: Red and Grandma now go into the hug within about a tenth of a second after the quiz closes (any leftover run is sped up). The hug pose fades and eases in instead of snapping, and the win card appears a quarter second later so the hug holds. Wolf pose unchanged (it needs new art to soften).
- Win card (PERFECT RUN! and YOU MADE IT!): the top HUD text (list name, round, hearts, score) fades behind the card so the top art no longer collides with it. Card position, stars, badges and buttons are untouched.
- Top bar on the game screen: Settings (gear) added next to How to play and Sound, so the bar matches the main screen (back, how to play, settings, sound). All four fit down to 320 px wide with no overlap with the list title. If a button's art ever fails to paint (for example in a file preview), a plain round fallback button shows instead so it can't vanish.
- Stage and characters: the scene is now a fixed shape (width x 0.43) on every screen instead of changing height with the browser window, so Red, Grandma and the wolf keep the same relative size and spacing on PC and iPhone. The wolf's lying/tripping offsets (22px, 60px, 8px) now scale with the sprite, so win and lose spacing between Red and the wolf matches at 360, 390 and 430 wide.
- Play again / Next list / Skip boss: the result card now fades out (about 0.18s) before the next round starts, so it no longer sits on top of GO! and the new list.
- Stale-build check: the game compares its version with version.json on the server and shows "New version ready, tap to refresh" if the page is old (web only, not local files). version.json is in the repo folder and currently says 0.3.5.
- Not changed: boss win/lose, normal lose, lose cards, button art, star spacing, quiz feedback.
- Needs commit: yes (index.html, CHANGELOG.md, version.json).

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
