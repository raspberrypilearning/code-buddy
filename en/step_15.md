## Wait for your turn

Keep track of when the player can click the buttons.

You're still working on the **code buddy sprite**.

![code buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 1

Make a variable called `accepting moves`{:class="block3variables"}, for all sprites.

![The Make a Variable button in Scratch.](images/make-a-variable.png){:width="250px"}

## Step 2

Set `accepting moves`{:class="block3variables"} to `0` when the **Green Flag** is clicked.

```blocks3
when green flag clicked
+set [accepting moves v] to [0]
switch costume to (normal v)
delete all of [player_moves v]
delete all of [buddy_moves v]
delete all of [all_moves v]
add [wave] to [all_moves v]
add [jump] to [all_moves v]
add [blink] to [all_moves v]
add [dance] to [all_moves v]
```

## Step 3

Set it to `1` when it is the player's turn.

```blocks3
if <(item (1) of [buddy_moves v]) = [dance]> then
switch costume to (dance v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
+set [accepting moves v] to [1]
start sound (you try v)
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
```

## Step 4

Set it back to `0` when the player has copied the moves.

```blocks3
if <(item (1) of [buddy_moves v]) = [dance]> then
switch costume to (dance v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
set [accepting moves v] to [1]
start sound (you try v)
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
+set [accepting moves v] to [0]
if <(buddy_moves :: list) = (player_moves :: list)> then
start sound (well done v)
say [Well done] for (1) seconds
else
start sound (uh oh v)
say [You went wrong. Try again] for (2) seconds
end
```

## Now run your code

Click the **Green Flag** and copy the move to check that `accepting moves`{:class="block3variables"} is `1` only on your turn.

![accepting moves changes to 1 on the player's turn.](images/step_15.gif){:width="450px"}
