# Known Issues

[Back to the README](README.md)

Someone on Reddit compiled this and actually played it, and found two things I had missed.

## The right wall grows a second wall

Some rows end in `||` instead of `|`, and once it's there it stays there for the rest of the game.

```
 | . . . . . . . . . .||
 | . . . . . . . . . .|a
 | . . . . . . . . . .|
```

(Yes, that's a stray `a` next to the board.)

To get it, start a game on Linux and mash `a`, `s` and `d` for about 15 seconds. It lands on different rows every time, so if nothing happens just keep going. If you don't touch the keyboard at all it never shows up.

## It eats a whole lot of CPU for a Tetris

More than 50% on the reader's machine and around 77% of a core on a Raspberry Pi 4. You don't even have to play, just start a game, leave it alone and look at it in `top` from another terminal.

## Suggestions from the same comment

- Rotate with `j` and `k`, one for each direction. Right now it's only `w`, which sits right next to the keys that move the piece, and it only turns one way.
- Different colours for the pieces, although they said it didn't bother them.
- Run it with sanitizers on top of the static analysis (`-g3 -fsanitize=address,undefined -fsanitize-trap=all`). They already did that once and it came out clean.
- Don't put the assertions in an `if`, just crash right away when one fails. I still have to think about this one, because rule 5 of the Power of 10 wants a recovery action and that's what the `if` is for.
