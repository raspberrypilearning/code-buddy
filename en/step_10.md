## Check the moves

Check if the player copied Code Buddy's moves.

You're still working on the **Code Buddy** sprite.

If the moves match, Code Buddy has another turn. If not, the game starts again.

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
set [accepting moves v] to [1]
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
set [accepting moves v] to [0]
perform_moves [player] :: custom
+if <(buddy_moves :: list) = (player_moves :: list)> then
say [Well done] for (1) seconds
broadcast (buddy turn v)
else
say [You went wrong. Try again] for (2) seconds
broadcast (start v)
end
```

## Now run your code

Copy Code Buddy's wave. Code Buddy adds another move each time you get it right.
