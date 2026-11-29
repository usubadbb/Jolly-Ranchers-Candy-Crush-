# 🍬 Candy Crush: Jolly Ranchers

Swap and match vibrant fruit-flavored candies inspired by the household favorite "Jolly Ranchers". A match-3 puzzle game built in **C++** with **SFML 3** as a Programming Fundamentals final project.

Clear all 5 levels before you run out of moves, and climb the leaderboard.

---

## 🎮 How to Play

1. Enter your name on the start screen and press **Enter**.
2. **Click** a candy to select it, then click an **adjacent** candy (up, down, left or right) to swap them.
3. Line up **3 or more** matching candies in a row or column to clear them and score points.
4. Reach the level's target score before your moves run out.

**Tips**
- A swap that makes no match is reversed and **does not cost a move**.
- Cleared candies make the ones above fall and new candies drop in, which can trigger **chain reactions** for extra points.
- Look for candies with a golden **"+"** badge. Matching one gives you **+1 extra move**.

---

## ✨ Features

- **5 levels** with rising difficulty: the target score goes up while your move count goes down

| Level | Target Score | Moves |
|:-----:|:------------:|:-----:|
| 1 | 300 | 20 |
| 2 | 400 | 18 |
| 3 | 500 | 16 |
| 4 | 600 | 14 |
| 5 | 700 | 12 |

- **9 × 9 game board** with 5 fruit-flavored candies: watermelon, cherry, grape, blueberry and green apple
- **Smooth animations** for swapping, clearing, falling and refilling candies
- **Cascade matching**: chain reactions resolve automatically
- **Bonus move candies**: a special golden "+" candy appears every 6 successful swaps
- **Sound effects and music**: background music plus sounds for selecting, swapping and game over
- **Leaderboard**: scores are saved to a file and the top 5 are shown during play
- **Personal bests**: each player's best score is remembered between sessions
- **Performance ranks** at the end of a run, based on your total score across all levels:
  - 🥉 **Candy Rookie**: below 500 points
  - 🥈 **Sweet Specialist**: 500 to 999 points
  - 🥇 **Candy Champion**: 1000 points or more
- **Play Again** button to restart straight from the game over screen
- Themed background with glowing colors and floating bubbles

---

## 🛠️ Built With

- **Language:** C++
- **Library:** [SFML 3.1.0](https://www.sfml-dev.org) (Graphics, Window, System, Audio)
- **IDE:** Visual Studio (x64)

---

## 📁 Project Structure

```
├── Main Candy Crush.cpp     # Game source code
├── assets/                  # Candy images (.png)
├── audio/                   # Music and sound effects
├── leaderboard.txt          # Saved leaderboard scores
├── personal_bests.txt       # Saved personal best scores
└── *.slnx / *.vcxproj       # Visual Studio project files
```

---

## ▶️ Running the Game

### Option 1: Run the packaged game (recommended)
Use the submitted zip file:
1. **Extract the whole zip** (don't run the game from inside the zip).
2. Double-click the `.exe` file.

The SFML DLLs are included, so nothing needs to be installed. Requires **Windows 64-bit**. If Windows reports a missing `VCRUNTIME` or `MSVCP` DLL, install the *Microsoft Visual C++ Redistributable (x64)*.

### Option 2: Build from source
1. Install **Visual Studio 2022 or later** with the *Desktop development with C++* workload.
2. Download **SFML 3.1.0** (Visual C++ 64-bit) from [sfml-dev.org](https://www.sfml-dev.org/download/).
3. Open the `.slnx` solution and set the project's SFML paths to your own SFML folder:
   - *C/C++ → General → Additional Include Directories*: `<SFML>\include`
   - *Linker → General → Additional Library Directories*: `<SFML>\lib`
   - *Linker → Input → Additional Dependencies*: `sfml-graphics.lib`, `sfml-window.lib`, `sfml-system.lib`, `sfml-audio.lib`
4. Set the configuration to **Release | x64** and build.
5. Copy the four `sfml-*-3.dll` files from `<SFML>\bin` next to the built `.exe`.
6. Make sure the `assets/` and `audio/` folders are in the same folder as the `.exe` before running.

> ⚠️ The game loads its files using relative paths, so it must be launched from the folder that contains `assets/` and `audio/`. Text is drawn using Arial from `C:\Windows\Fonts`.

---

## 👥 Credits

Made collaboratively by **Usman Atique**, **Haris Jamshaid** and **Azan Saleem**.

Supervised by **Hussain Malik**.

*Programming Fundamentals Final Project*
