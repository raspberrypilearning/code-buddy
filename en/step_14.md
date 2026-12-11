## Play your sounds

Make Code Buddy talk.

You're still working on the **Code Buddy** sprite.

## Step 1

Click on the **Code** tab.

![The Code tab.](images/code-tab.png){:width="450px"}

## Step 2

Play `watch me` at the start of Code Buddy's turn.

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
+start sound (watch me v)
say [Watch me] for (1) seconds
```

## Step 3

Play your other sounds on the player's turn.

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
set [accepting moves v] to [1]
+start sound (you try v)
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
set [accepting moves v] to [0]
perform_moves [player] :: custom
if <(buddy_moves :: list) = (player_moves :: list)> then
change [score v] by (1)
+start sound (well done v)
say [Well done] for (1) seconds
broadcast (buddy turn v)
else
+start sound (uh oh v)
say [You went wrong. Try again] for (2) seconds
say (join [Your score was ] (score)) for (2) seconds
broadcast (start v)
end
```

## Now run your code

Play the game. Code Buddy talks to you in your voice.
