## Perform the moves

Make a block that does every move in Code Buddy's list.

You're still working on the **Code Buddy** sprite.

## Step 1

Make a variable called `move`{:class="block3variables"} for all sprites. Untick it.

![The Make a Variable button in Scratch.](images/make-a-variable.png){:width="250px"}

## Step 2

Click **Make a Block**. Name the block `perform_moves`, add an input called `player or buddy`, then click **OK**.

## Step 3

Go through `buddy_moves`{:class="block3variables"} one at a time and perform each move.

```blocks3
define perform_moves (player or buddy)
set [move v] to [1]
if <(player or buddy :: custom-arg) = [buddy]> then
repeat (length of [buddy_moves v])
perform_move (item (move) of [buddy_moves v]) :: custom
change [move v] by (1)
end
else
end
```

You'll fill in the `else`{:class="block3control"} part later, for the player's moves.
