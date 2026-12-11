## Code Buddy's turn

Code Buddy adds a random move to its list, then shows you all its moves.

You're still working on the **Code Buddy** sprite.

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
say [Watch me] for (1) seconds
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
perform_moves [buddy] :: custom
```

## Now run your code

Click the **Green Flag**. Code Buddy says "Watch me" and does a move.
