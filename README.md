# Word Scramble Game 🎮

A two-level word puzzle game built with **Java Swing**. Unscramble category words in Level 1, then build as many words as you can from a set of scrambled letters in Level 2 — all wrapped in an animated purple UI with bubbles, birds, stars and confetti.

## Features

### Level 1 — Categorized Word Game
- Unscramble words from 10 categories: Countries, Animals, Colors, Sports, Science, Food, School, Nature, Transport and House
- **20 seconds** per word
- **3 chances** — a wrong answer or a timeout costs one chance
- **50 points** per correct word
- Words never repeat within a game
- Animated background (birds, stars, clouds) and confetti on success
- Finish Level 1 to continue to Level 2, replay, or return to the main menu

### Level 2 — Word Scramble
- You get **5 scrambled letters** — form **3 three-letter words, 2 four-letter words and 1 five-letter word**
- Click tiles to build a word; valid words are detected and placed in the grid automatically
- **3 rounds**, each with a **3-minute** timer and health bar
- **30 points** per word found
- **Hint button** reveals a letter (−10 points, max 4 hints per round)
- **Bonus reveal**: a free letter is revealed after you find 2 words
- Shuffle the tiles, pause, view found words, and toggle sound/music options from the pause menu

## Requirements

- Java Development Kit (JDK) 8 or newer

## How to Run

```bash
git clone https://github.com/<your-username>/word-game.git
cd word-game

# compile
javac *.java

# run (from the project folder, so the .txt data files are found)
java WordScrambleGame
```

> The game reads `word_sets.txt` and `categories.txt` from the **current working directory**, so run it from the project root.

## Project Structure

| File | Description |
|------|-------------|
| `WordScrambleGame.java` | Main window (`JFrame`), entry point, Level 2 flow (rounds, timer, hints) |
| `CategoryGame.java` | Level 1 logic: categories, scrambling, timer, chances, scoring |
| `GameLogic.java` | Level 2 word checking, grid placement, letter reveal |
| `GameState.java` | Level 2 state (round, score, time, hints, found words) |
| `UIManager.java` | All screens and custom-painted UI (menu, game, pause, results) |
| `AnimationManager.java` / `Bubble.java` | Background bubbles, tile and shuffle animations |
| `CategoryAnimationManager.java` | Level 1 animations (birds, stars, clouds, confetti) |
| `FileManager.java` / `WordSet.java` | Load/save word sets from file |
| `word_sets.txt` | Level 2 puzzles |
| `categories.txt` | Level 1 categories and words |

## Customizing the Words

**Level 2 puzzles** — add a line to `word_sets.txt`:

```
LETTERS,word3a,word3b,word3c,word4a,word4b,word5
SHSMA,HAM,HAS,ASH,MASH,MASS,SMASH
```

Each line needs exactly 7 comma-separated values: the 5 scrambled letters, then three 3-letter words, two 4-letter words and one 5-letter word.

**Level 1 categories** — edit `categories.txt`. A category name is an uppercase line, followed by a line of comma-separated words:

```
ANIMALS
TIGER,LION,ZEBRA,MONKEY
```

If `categories.txt` is missing, the game falls back to a built-in set of 6 categories.

## Tech

- Java, Swing / AWT (`Graphics2D` custom rendering)
- `java.util.Timer` for game timers and animations
- Plain-text data files — no external dependencies

## License

Add a license of your choice (e.g. MIT).
