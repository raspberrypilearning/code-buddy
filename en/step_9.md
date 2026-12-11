## Show your moves

Code Buddy copies the player's moves, so they can see what they did.

You're still working on the **Code Buddy** sprite.

## Step 1

Fill in the `else`{:class="block3control"} part of `perform_moves`{:class="block3custom"} to go through `player_moves`{:class="block3variables"}.

```blocks3
define perform_moves (player or buddy)
set [move v] to [1]
if <(player or buddy :: custom-arg) = [buddy]> then
repeat (length of [buddy_moves v])
perform_move (item (move) of [buddy_moves v]) :: custom
change [move v] by (1)
end
else
+repeat (length of [player_moves v])
perform_move (item (move) of [player_moves v]) :: custom
change [move v] by (1)
end
end
```

## Step 2

Perform the player's moves at the end of their turn.

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
set [accepting moves v] to [1]
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
set [accepting moves v] to [0]
+perform_moves [player] :: custom
```

## Now run your code

Click the **Green Flag**, then click **Wave** on your turn. Code Buddy waves.
