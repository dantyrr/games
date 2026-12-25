# Ad-Free Games

## ▶ [Play them all here: dantyrr.github.io/games](https://dantyrr.github.io/games/)

One page with every game on it. Tap a box to play. Nothing to buy with real money.

| | Game | Players | Play | Code |
| --- | --- | --- | --- | --- |
| <img src="covers/penguin.webp" width="90" alt=""> | **Penguin Smash-Up** | 1 or 2 | [Play](https://dantyrr.github.io/penguin-smashup/) | [penguin-smashup](https://github.com/dantyrr/penguin-smashup) |
| <img src="covers/snake.webp" width="90" alt=""> | **Snakes & Acres** | 1 | [Play](https://dantyrr.github.io/penguin-smashup/snake/) | [penguin-smashup/snake](https://github.com/dantyrr/penguin-smashup/tree/main/snake) |
| <img src="covers/fletch.webp" width="90" alt=""> | **Fletch** | 1 | [Play](https://dantyrr.github.io/fletch/) | [fletch](https://github.com/dantyrr/fletch) |
| <img src="covers/dogs.webp" width="90" alt=""> | **Long Dogs Hate Baths** | 2 | [Play](https://dantyrr.github.io/long-dogs-hate-baths/) | [long-dogs-hate-baths](https://github.com/dantyrr/long-dogs-hate-baths) |
| <img src="covers/run.webp" width="90" alt=""> | **Big Silly Run** | 1 or 2 | [Play](https://dantyrr.github.io/big-silly-run/) | [big-silly-run](https://github.com/dantyrr/big-silly-run) |
| <img src="covers/castle.webp" width="90" alt=""> | **Castle Kaboom** | 1 or 2 | [Play](https://dantyrr.github.io/castle-kaboom/) | [castle-kaboom](https://github.com/dantyrr/castle-kaboom) |
| <img src="covers/captain.webp" width="90" alt=""> | **Captain Boom** | 1 | [Play](https://dantyrr.github.io/captain-boom/) | [captain-boom](https://github.com/dantyrr/captain-boom) |
| <img src="covers/spire.webp" width="90" alt=""> | **Spire Guardians** | 1 | [Play](https://jackbtyrrell.github.io/spire-guardians/) | [jackbtyrrell/spire-guardians](https://github.com/jackbtyrrell/spire-guardians) |
| <img src="covers/zombies.webp" width="90" alt=""> | **Blast-O-Zombies** | 1 | [Play](https://smtyrrell.github.io/blast-o-zombies/) | [smtyrrell/blast-o-zombies](https://github.com/smtyrrell/blast-o-zombies) |
| <img src="covers/sudoku.webp" width="90" alt=""> | **Sudoku** | 1 | [Play](https://dantyrr.github.io/Ad-free-Custom-Sudoku-App-for-Iphone/) | [Ad-free-Custom-Sudoku-App-for-Iphone](https://github.com/dantyrr/Ad-free-Custom-Sudoku-App-for-Iphone) |
| <img src="covers/robot.webp" width="90" alt=""> | **I'm Not a Robot** | 1 | [Play](https://dantyrr.github.io/ImNotARobot/) | [ImNotARobot](https://github.com/dantyrr/ImNotARobot) |

Each game lives in its own repository. This one only holds the page that links to them, so changing a game never means changing anything here.

## Adding a game

1. In the game's repository, turn on **Settings > Pages > Deploy from a branch**, `main`, `/ (root)`.
2. Put a square picture, 640 by 640, in `covers/`.
3. In `index.html`, copy one `<li>` block and change the link, picture, name, line and players. `data-players` is `1`, `2` or `1 2`, and the buttons at the top use it.
4. Add a row to the table above.

## Fonts

Bagel Fat One and Nunito, both under the SIL Open Font License. The licences are in `art/`. The dog is Noodle from Long Dogs Hate Baths.
