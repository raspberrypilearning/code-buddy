## Your turn

Code Buddy asks the player to copy the move.

You're still working on the **code buddy sprite**.

![code buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 1

Make a list called `player_moves`{:class="block3variables"}, for all sprites.

## Step 2

Empty `player_moves`{:class="block3variables"} when the **Green Flag** is clicked.

```blocks3
when green flag clicked
switch costume to (normal v)
+delete all of [player_moves v]
delete all of [buddy_moves v]
delete all of [all_moves v]
add [wave] to [all_moves v]
add [jump] to [all_moves v]
add [blink] to [all_moves v]
add [dance] to [all_moves v]
start sound (watch me v)
say [Watch me] for (1) seconds
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
if <(item (1) of [buddy_moves v]) = [wave]> then
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(item (1) of [buddy_moves v]) = [jump]> then
switch costume to (jump v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(item (1) of [buddy_moves v]) = [blink]> then
switch costume to (blink v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(item (1) of [buddy_moves v]) = [dance]> then
switch costume to (dance v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
```

## Step 3

Say 'You try' after the moves.

```blocks3
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
if <(item (1) of [buddy_moves v]) = [wave]> then
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(item (1) of [buddy_moves v]) = [jump]> then
switch costume to (jump v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(item (1) of [buddy_moves v]) = [blink]> then
switch costume to (blink v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(item (1) of [buddy_moves v]) = [dance]> then
switch costume to (dance v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
+say [You try] for (1) seconds
```

## Step 4

Add a `wait until`{:class="block3control"} block.

```blocks3
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
if <(item (1) of [buddy_moves v]) = [wave]> then
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(item (1) of [buddy_moves v]) = [jump]> then
switch costume to (jump v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(item (1) of [buddy_moves v]) = [blink]> then
switch costume to (blink v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(item (1) of [buddy_moves v]) = [dance]> then
switch costume to (dance v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
say [You try] for (1) seconds
+wait until <>
```

## Step 5

Wait until `player_moves`{:class="block3variables"} has as many moves as `buddy_moves`{:class="block3variables"}.

```blocks3
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
if <(item (1) of [buddy_moves v]) = [wave]> then
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(item (1) of [buddy_moves v]) = [jump]> then
switch costume to (jump v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(item (1) of [buddy_moves v]) = [blink]> then
switch costume to (blink v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(item (1) of [buddy_moves v]) = [dance]> then
switch costume to (dance v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
```

## Now run your code

Click the **Green Flag** to check that Code Buddy shows a move, then says 'You try'.

![Code Buddy shows a move, then says You try.](images/step_8.gif){:width="450px"}
