[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/lxu5650-dotcom/makefun-wordfall-game/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/lxu5650-dotcom/makefun-wordfall-game/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

# Wordfall — a real-time falling-letter word game

Entry for the make.fun bounty
[Build a Word Game People Want to Play](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
($100 USDC prize pool, ends Mon, Dec 7, 4:00 AM CST).

## Play it

Open `game/index.html` in any browser. No server, no network, no install.

## Rules

- Letter tiles rain into an 8×8 board, one every few seconds, into a random
  column. The rain falls faster as you level up.
- Click tiles in the order you want to spell (or type the letters — the
  lowest matching tile is picked). Press **Spell it** or **Enter**.
- Real English words of 3–7 letters clear their tiles and score
  **length² × 10** points: a 3-letter word is 90, a 7-letter word is 490.
- **Combos:** spell another word within 5 seconds and it scores double,
  then triple, until the chain breaks.
- **Wildcard ★:** a rare shimmering tile that stands for any letter you need.
- **Level up:** every 5 words the rain falls faster. Game over when any
  column fills to 8 tiles. Best score is kept in your browser.

## Controls

- Mouse / touch: click tiles to select, click again to deselect.
- Keyboard: type letters to pick tiles, Enter to submit, Backspace to undo
  the last letter, Esc to clear the selection.
- Pause, Restart and Sound toggle buttons above the rules.

## The wordplay at its heart

Most word games are calm and turn-based (Wordle, Scrabble): you think as
long as you like. Wordfall is real-time — the letters keep coming whether
you are ready or not. Every move is a gamble between the safe short word
now and the big word you are one letter away from, while the pile keeps
growing. The dictionary is an embedded list of ~860 common English words
(from the public-domain Google 10,000 English frequency list).
