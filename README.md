# Times Table Dungeon

A turn-based multiplication dungeon crawler for the classroom. Ten groups share
one numpad and fight their way to a final boss by answering multiplication.

**▶ Play: https://lordnincompoop.github.io/times-table-dungeon/**

**Teacher's guide: https://lordnincompoop.github.io/times-table-dungeon/how-to-play.html**

## What it is

- One HTML file, ~100 KB. No installation, no build step, no internet needed once loaded.
- Runs on old classroom machines — the whole scene draws in well under a millisecond a frame.
- Designed for **one numpad passed between groups**. Everything is reachable from
  the number keys and `Enter`; a mouse is never required.
- Built to be played by children who can't read yet: groups are coloured numbers,
  results are symbols and arithmetic.

## Playing it offline

Download `index.html` and double-click it. That's the whole install, and it's the
recommended way to run a lesson — no dependency on the school wifi.

## Controls

| Key | Does |
| --- | --- |
| `0`–`9` | Type the answer |
| `Enter` | Attack, and claim the numpad on a hand-off |
| `Backspace` | Delete a digit |
| `Esc` | Clear the answer |
| `P` | Drink a potion |
| `F` | Show the FPS meter |
| `G` | Toggle low graphics |

A game controller also works if one is connected: d-pad to move, `A` to press,
`Start` to attack.

## How a lesson runs

Each group has its own health. A wrong answer costs that group health; at zero they
go down, and the next group gets one easy question to rescue them. Easy questions
come three to a turn, a medium or hard one is a turn on its own and pays far better.
Clearing four rooms and a boss completes a floor.

The setup screen covers group count and names, question difficulty mix, lesson
length, monster strength, and whether one numpad is being passed around.

At the end you get a leaderboard by points, accuracy broken down by difficulty,
and a list of the exact facts the class kept getting wrong.
