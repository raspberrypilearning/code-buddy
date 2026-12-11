## Keep score

Count how many rounds the player gets right.

## Step 1

Click on the **Code Buddy** sprite. Make a variable called `score`{:class="block3variables"} for all sprites. Untick it.

## Step 2

Set `score`{:class="block3variables"} to `0` when the game starts.

```blocks3
when I receive [start v]
set [accepting moves v] to [0]
switch costume to (normal v)
delete all of [player_moves v]
delete all of [buddy_moves v]
delete all of [all_moves v]
add [wave] to [all_moves v]
add [jump] to [all_moves v]
add [blink] to [all_moves v]
add [dance] to [all_moves v]
+set [score v] to [0]
broadcast (buddy turn v)
```

## Step 3

Add 1 to `score`{:class="block3variables"} for each right round. Tell the player their score when they go wrong.

```blocks3
if <(buddy_moves :: list) = (player_moves :: list)> then
+change [score v] by (1)
say [Well done] for (1) seconds
broadcast (buddy turn v)
else
say [You went wrong. Try again] for (2) seconds
+say (join [Your score was ] (score)) for (2) seconds
broadcast (start v)
end
```

## Now run your code

Play the game until you go wrong. Code Buddy tells you your score.
