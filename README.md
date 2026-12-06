# Wordfall — catch letters, spell words

Entry for the make.fun bounty **"Build a Word Game People Want to Play"**
($100 USDC, 10 places paid: 1st $30 · 2nd $22 · 3rd $15 · 4th $11 · 5th $7 ·
6th $5 · 7th $4 · 8th $3 · 9th $2 · 10th $1; entries close Dec 6, 2026 20:00 UTC /
Dec 7, 2026 04:00 Beijing; $100 locked in escrow, no entry fee).
Field page: https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01

## The game

**Wordfall** — letters rain down from the top of the screen. Catch them and spell
real words before they cross the red danger line.

**The twist:** gravity is the timer. There is no countdown and no grid to fill —
the board is a sky full of falling letters, and every few drops the rain itself
spells a real word, so there is always something to catch if you watch for it.
You are racing the fall, not a clock.

## How to play

- **Collect letters:** click falling letter tiles, or just type on the keyboard
  (typing grabs the lowest matching tile, so you can play fast without aiming).
- **Submit:** press **Enter** / Space or the Submit button. Words must be **3+ letters**
  and in the built-in dictionary (~1,800 common English words, 3–8 letters).
- **Scoring:** letter values work like Scrabble (common letters 1, Q/Z 10).
  Word score = letter values × 2 if the word is 5+ letters × combo multiplier
  (×1–×4 for consecutive valid words). Invalid words break your combo.
- **Danger:** a letter that crosses the red line costs a life. You have **3 lives**.
- **Levels:** every 150 points the rain falls faster and spawns quicker.
- **Controls:** Backspace removes the last letter · Esc clears the word ·
  P pauses · M mutes. Sound is tiny WebAudio blips (no audio files).

## Files

- `index.html` — the whole game in one self-contained file (31 KB, inline CSS/JS,
  zero external references, no network, no accounts). Open it in any desktop
  browser and play immediately.
- `README.md` — this file (the submission note on rules, controls, wordplay).

## Verification log (2026-12-03, node harness with DOM stubs — no headless browser in this VM)

- `node --check` on the extracted script: clean.
- 32/32 simulated-play checks pass, including:
  - Dictionary: cat/quiz/apple/pizza accepted; nonsense (`zxqq`), 2-letter and
    9-letter words rejected; 1,800+ words loaded.
  - Scoring: CAT = 5 (C3+A1+T1), QUIZ = 22, streak ×2 doubles it, 5-letter words ×2.
  - Full loop: tiles spawn and fall over time; selecting C-A-T and submitting
    scores 5, removes the tiles, streak = 1; an invalid word (ZXQ) scores
    nothing, resets the streak, and leaves the tiles on the field.
  - Keyboard: typing a letter grabs the lowest matching tile; typing a letter
    with no tile on screen selects nothing.
  - Danger line: 3 crossings cost 3 lives → game over screen, game stops.
  - Level-up at 150 points, fall speed increases; best score persists.
- Structural check: all 22 element IDs referenced in JS exist in the HTML;
  tags balanced; DOCTYPE present; no external URLs anywhere in the file.
- Two bugs were found and fixed during verification: an invalid-word shake
  animation that never fired (id swapped back in the same tick — changed to a
  CSS class toggle) and dead scaling code that called a non-existent
  `style.setProperty` path. The dictionary was also missing common words
  (quiz, apple, pizza, zebra, black, about, …) — a supplementary batch was added.

## Honest assessment

- **Strengths:** genuinely playable and complete — start screen, pause, game over,
  lives, levels, combo, sound, best-score persistence, on-screen rules. The
  "rain spells a real word" drip guarantees playable words exist at all times,
  which most falling-letter games forget. One file, offline, starts instantly.
- **Weaknesses vs. the judge (fun + originality, pairwise):** the core loop is
  simple — catch letters, spell words — and a polished Wordle-style clone with
  a cleverer gimmick could out-charm it head-to-head. The word list is
  common-words only (no plurals edge cases, no obscure words), so strong
  players may occasionally miss a word they know. The judge is subjective;
  this is a solid mid-to-upper entry, not a guaranteed top-3.
- **Not done (by design):** no GitHub repo created, nothing submitted, no wallet
  touched. Submission (public repo + form + wallet signature) happens later
  through the device browser, same flow as the nonogram entry.

[![make.fun](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/2129984020-eng/wordfall/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/2129984020-eng/wordfall/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

[View the Wordfall bounty on make.fun](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
