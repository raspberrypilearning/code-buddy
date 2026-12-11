## Show every move

Show all of the moves in `buddy_moves`{:class="block3variables"}, in order.

You're still working on the **code buddy sprite**.

![code buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 1

Make a variable called `move`{:class="block3variables"}, for all sprites.

![The Make a Variable button in Scratch.](images/make-a-variable.png){:width="250px"}

## Step 2

Set `move`{:class="block3variables"} to `1` before `perform_move`{:class="block3myblocks"}.

```blocks3
when I receive [buddy turn v]
start sound (watch me v)
say [Watch me] for (1) seconds
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
+set [move v] to [1]
perform_move (item (1) of [buddy_moves v])
broadcast (player turn v)
```

## Step 3

Put a `repeat`{:class="block3control"} block around `perform_move`{:class="block3myblocks"}.

Repeat it once for each move in `buddy_moves`{:class="block3variables"}.

```blocks3
when I receive [buddy turn v]
start sound (watch me v)
say [Watch me] for (1) seconds
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
set [move v] to [1]
+repeat (length of [buddy_moves v])
perform_move (item (1) of [buddy_moves v])
+end
broadcast (player turn v)
```

## Step 4

Drag `move`{:class="block3variables"} into the `item of`{:class="block3variables"} block in place of `1`.

```blocks3
when I receive [buddy turn v]
start sound (watch me v)
say [Watch me] for (1) seconds
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
set [move v] to [1]
repeat (length of [buddy_moves v])
perform_move (item (move) of [buddy_moves v])
end
broadcast (player turn v)
```

## Step 5

Add `1` to `move`{:class="block3variables"} after each move.

```blocks3
when I receive [buddy turn v]
start sound (watch me v)
say [Watch me] for (1) seconds
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
set [move v] to [1]
repeat (length of [buddy_moves v])
perform_move (item (move) of [buddy_moves v])
+change [move v] by (1)
end
broadcast (player turn v)
```

## Step 6

Open **Variables** and untick `move`{:class="block3variables"}, `buddy_moves`{:class="block3variables"} and `player_moves`{:class="block3variables"}.

## Now run your code

Click the **Green Flag** and copy the first move to check that Code Buddy shows two moves next.

![Code Buddy shows two moves.](images/step_20.gif){:width="450px"}
