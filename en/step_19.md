## Make a move block

Put the moves in a block of their own, so they are easy to find and change.

You're still working on the **code buddy sprite**.

![code buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 1

Click on **My Blocks**, then click **Make a Block**.

![The Make a Block button.](images/make-block.png){:width="250px"}

## Step 2

Name the block `perform_move`.

Click **Add an input** and name it `move`.

Click **OK**.

## Step 3

Drag the first `if then`{:class="block3control"} block, and all the blocks under it, to the `define perform_move`{:class="block3myblocks"} block.

## Step 4

Drag the `broadcast player turn`{:class="block3events"} block back to the end of the `buddy turn`{:class="block3events"} script.

```blocks3
when I receive [buddy turn v]
start sound (watch me v)
say [Watch me] for (1) seconds
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
broadcast (player turn v)
```

## Step 5

Drag `move`{:class="block3myblocks"} from the `define perform_move`{:class="block3myblocks"} block into each `if then`{:class="block3control"} block, in place of the `item of`{:class="block3variables"} block.

```blocks3
define perform_move (move)
if <(move :: custom-arg) = [wave]> then
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(move :: custom-arg) = [jump]> then
switch costume to (jump v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(move :: custom-arg) = [blink]> then
switch costume to (blink v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(move :: custom-arg) = [dance]> then
switch costume to (dance v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
```

## Step 6

Add your `perform_move`{:class="block3myblocks"} block before the `broadcast`{:class="block3events"} block.

Put an `item of`{:class="block3variables"} block set to `buddy_moves`{:class="block3variables"} into it.

```blocks3
when I receive [buddy turn v]
start sound (watch me v)
say [Watch me] for (1) seconds
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
+perform_move (item (1) of [buddy_moves v])
broadcast (player turn v)
```

## Now run your code

Click the **Green Flag** to check that Code Buddy still shows the first move in `buddy_moves`{:class="block3variables"}.

![Code Buddy shows the first move in buddy_moves.](images/step_19.gif){:width="450px"}
