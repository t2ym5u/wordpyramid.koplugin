# Changelog

## [1.3.1] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.3.0] - 2026-12-09

### Added
- Twice as much English content: 474 riddles (was 180), 295 against-the-clock
  themes (110), 258 proper-name themes (120), 423 Great-Pyramid sets (200)
  and 1,848 ping-pong words (858). The no-repeat history (4,000 items per
  language) still covers all of them, so the new items come up before any
  repeats.

### Changed
- Picks up game-common 1.25.0: board zoom with clue bands on every side,
  board refreshes through the screen.
- Content in both languages no longer uses characters, films or brands still
  under copyright or trademark (superheroes, Star Wars, Harry Potter, Tolkien,
  Disney, Peanuts, Muppets, Tintin, Astérix, Lucky Luke, Spirou, Le Petit
  Prince, Pagnol's characters, film titles...) nor Guy Fawkes. Public-domain
  tales, myths and classic books stay. Removed themes and riddles are dropped;
  Great-Pyramid sets keep their size, with public-domain book, play, song and
  fable titles in place of film titles. French: 412 riddles (was 433), 254
  against-the-clock themes (260), 218 proper-name themes (234), 1,799
  ping-pong words (1,820). Items dealt in a given session can differ from
  before.

## [1.2.9] - 2026-12-09

### Changed
- Picks up game-common 1.24.0: a shared Display setting in the menu (larger
  text, thicker grid lines, landscape controls on the left; one choice for
  every game), and the Records screen and Daily Challenge solves where the
  game reports them.

## [1.2.8] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.2.7] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.2.6] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.2.5] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action (timer tick, computer's
  move, card flip) no longer runs once the game is closed or a new game has
  started, and the game is saved a few seconds after a move instead of after
  every one, and at once on close, suspend or power-off.
- The README screenshot shows the game in English.

## [1.2.4] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.2.3] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.2.2] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.2.1] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.2.0] - 2026-11-10

### Added
- Twice as much French content: 433 riddles (was 214), 260 against-the-clock
  themes (126), 234 proper-name themes (116), 345 Great-Pyramid sets (172)
  and 1,820 ping-pong words (891). The game remembers the last 4,000 items
  it dealt (was 2,000), so it goes through all of them before repeating.

## [1.1.3] - 2026-11-09

### Fixed
- A language tried once in the game no longer sticks for good: the game
  now starts in KOReader's language (French when KOReader is in French),
  and a language picked in the game holds until KOReader's language changes.

## [1.1.2] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.1.1] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.1.0] - 2026-11-03

### Changed
- Riddles, names, themes, words and pyramids are remembered across games
  until every item of their kind has been played (the whole content, instead
  of the last 600 items), and as soon as they are dealt rather than at the
  end of a game. What was already remembered is carried over.

## [1.0.2] - 2026-11-02

### Changed
- Family-friendly content: replaced « crotte », « Le Dîner de cons »,
  « Enfoirés » (French) and "Damn with faint praise" (English).

## [1.0.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.0.0] - 2026-10-30

### Added
- First release: a word-guessing party game for four players (two teams of
  two), inspired by the classic French TV word game format; every one-word
  clue costs a brick.
- Riddles (6 offered, 2 per team, 5 words with 13 bricks, +1 for the answer,
  unused bricks as a bonus), ping-pong (5 words back and forth, 13 bricks,
  5 per word), against the clock (4 themes, 30 s, up to 7 words), proper names
  (6 themes of 4 names, brick bids to take a name over, sudden death on a tie).
- The Great Pyramid final: 6 expressions in 1 minute, all or nothing, drawn
  as a 3-2-1 pyramid; Final again.
- Settings: content language, round 2 (ping-pong, against the clock, or both),
  bricks per name (3/4/5), prizes (fake euros or points), player names.
- Hand-over screen before every turn; save/restore never on a visible word.
- French and English content written natively: 214/180 riddles, 116/120
  proper-name themes, 126/110 against-the-clock themes, 172/200 pyramid sets,
  891/858 ping-pong words.
