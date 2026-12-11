## Make a wave move

Make a block that shows a move.

You're still working on the **Code Buddy sprite**.

![Code Buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 1

Click on **My Blocks**, then click **Make a Block**.

![The Make a Block button.](images/make-block.png){:width="250px"}

## Step 2

Name the block `perform_move`.

Click **Add an input**, name it `move`, then click **OK**.

## Step 3

Add an `if then`{:class="block3control"} block under `define perform_move`{:class="block3myblocks"}.

```blocks3
define perform_move (move)
+if <> then
+end
```

## Step 4

Check if `move`{:class="block3myblocks"} is 'wave'.

Drag the `move`{:class="block3myblocks"} input from the `define`{:class="block3myblocks"} block into the `equals`{:class="block3operators"} block.

```blocks3
define perform_move (move)
if <(move :: custom-arg) = [wave]> then
end
```

## Step 5

Switch to the wave costume, then wait.

```blocks3
define perform_move (move)
if <(move :: custom-arg) = [wave]> then
+switch costume to (wave v)
+wait (0.5) seconds
end
```

## Step 6

Switch back to the normal costume, then wait.

```blocks3
define perform_move (move)
if <(move :: custom-arg) = [wave]> then
switch costume to (wave v)
wait (0.5) seconds
+switch costume to (normal v)
+wait (0.5) seconds
end
```

## Step 7

Use your new block after Code Buddy says 'Watch me'.

Type 'wave' into it.

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
start sound (watch me v)
say [Watch me] for (1) seconds
+perform_move [wave]
```

## Now run your code

Click the **Green Flag** to check that Code Buddy says 'Watch me', then waves.

![Code Buddy waves.](images/step_4.gif){:width="450px"}
