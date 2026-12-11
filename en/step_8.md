## Your turn

Let the player click the buttons after Code Buddy's turn.

## Step 1

Click on the **Code Buddy** sprite.

## Step 2

Send a new message called `player turn`{:class="block3events"} at the end of Code Buddy's turn.

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
say [Watch me] for (1) seconds
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
perform_moves [buddy] :: custom
+broadcast (player turn v)
```

## Step 3

On the player's turn, wait until they have clicked as many moves as Code Buddy did.

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
set [accepting moves v] to [1]
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
set [accepting moves v] to [0]
```

## Step 4

Stop the player clicking before the game starts.

```blocks3
when I receive [start v]
+set [accepting moves v] to [0]
switch costume to (normal v)
+delete all of [player_moves v]
delete all of [buddy_moves v]
```

## Now run your code

Click the **Green Flag**. Wait for "You try", then click the **Wave** button. It gets bigger and pops.
