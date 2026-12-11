## Your turn

Make Code Buddy wait for the player to copy the moves.

You're still working on the **Code Buddy sprite**.

![Code Buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 1

Make a list called `player_moves`{:class="block3variables"}.

Untick its box.

## Step 2

Make a variable called `accepting moves`{:class="block3variables"}.

![The Make a Variable button in Scratch.](images/make-a-variable.png){:width="250px"}

Untick its box.

## Step 3

When the game starts, set `accepting moves`{:class="block3variables"} to `0` and empty `player_moves`{:class="block3variables"}.

```blocks3
when I receive [start v]
+set [accepting moves v] to [0]
switch costume to (normal v)
+delete all of [player_moves v]
delete all of [buddy_moves v]
```

## Step 4

Send a new message called `player turn`{:class="block3events"} at the end of Code Buddy's turn.

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
start sound (watch me v)
say [Watch me] for (1) seconds
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
perform_move (item (1) of [buddy_moves v])
+broadcast (player turn v)
```

## Step 5

On the player's turn, empty `player_moves`{:class="block3variables"} and set `accepting moves`{:class="block3variables"} to `1`.

Then say 'You try'.

```blocks3
+when I receive [player turn v]
+delete all of [player_moves v]
+set [accepting moves v] to [1]
+say [You try] for (1) seconds
```

## Step 6

Wait until the player has done as many moves as Code Buddy.

Then set `accepting moves`{:class="block3variables"} back to `0`.

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
set [accepting moves v] to [1]
say [You try] for (1) seconds
+wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
+set [accepting moves v] to [0]
```

## Step 7

Add an `if else`{:class="block3control"} block.

Check if the two lists are the same.

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
set [accepting moves v] to [1]
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
set [accepting moves v] to [0]
+if <(buddy_moves :: list) = (player_moves :: list)> then
else
+end
```

## Step 8

If the moves match, say 'Well done' and start Code Buddy's next turn.

If not, say 'You went wrong.

Try again' and start the game again.

```blocks3
if <(buddy_moves :: list) = (player_moves :: list)> then
+say [Well done] for (1) seconds
+broadcast (buddy turn v)
else
+say [You went wrong. Try again] for (2) seconds
+broadcast (start v)
end
```

## Now run your code

Click the **Green Flag** to check that Code Buddy shows a move, then says 'You try'.

![Code Buddy says You try.](images/step_7.gif){:width="450px"}
