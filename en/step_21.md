## Start again

Start the game again when the player goes wrong.

You're still working on the **code buddy sprite**.

![code buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 1

Drag the blocks under `when green flag clicked`{:class="block3events"} away from it.

## Step 2

Send a new message called `start`{:class="block3events"} when the **Green Flag** is clicked.

```blocks3
+when green flag clicked
+broadcast (start v)
```

## Step 3

Add a `when I receive`{:class="block3events"} block for `start`{:class="block3events"} on top of the blocks you moved.

```blocks3
+when I receive [start v]
set [accepting moves v] to [0]
switch costume to (normal v)
delete all of [player_moves v]
delete all of [buddy_moves v]
delete all of [all_moves v]
add [wave] to [all_moves v]
add [jump] to [all_moves v]
add [blink] to [all_moves v]
add [dance] to [all_moves v]
broadcast (buddy turn v)
```

## Step 4

Send the `start`{:class="block3events"} message when the moves do not match.

```blocks3
if <(buddy_moves :: list) = (player_moves :: list)> then
start sound (well done v)
say [Well done] for (1) seconds
broadcast (buddy turn v)
else
start sound (uh oh v)
say [You went wrong. Try again] for (2) seconds
+broadcast (start v)
end
```

## Now run your code

Click the **Green Flag** and click the wrong button to check that Code Buddy starts again with one move.

![Code Buddy starts again after a wrong answer.](images/step_21.gif){:width="450px"}
