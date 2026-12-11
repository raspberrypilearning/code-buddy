## Check the moves

Code Buddy checks if the player copied the moves.

## Step 1

Click on the **code buddy sprite**.

![code buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 2

Add an `if else`{:class="block3control"} block at the end of the script.

```blocks3
if <(item (1) of [buddy_moves v]) = [dance]> then
switch costume to (dance v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
start sound (you try v)
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
+if <> then
else
+end
```

## Step 3

Drag an `equals`{:class="block3operators"} block into the `if else`{:class="block3control"} block.

Put `buddy_moves`{:class="block3variables"} on the left and `player_moves`{:class="block3variables"} on the right.

```blocks3
if <(item (1) of [buddy_moves v]) = [dance]> then
switch costume to (dance v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
start sound (you try v)
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
if <(buddy_moves :: list) = (player_moves :: list)> then
else
end
```

## Step 4

Say 'Well done' if the moves match.

```blocks3
if <(item (1) of [buddy_moves v]) = [dance]> then
switch costume to (dance v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
start sound (you try v)
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
if <(buddy_moves :: list) = (player_moves :: list)> then
+say [Well done] for (1) seconds
else
end
```

## Step 5

Say that the player went wrong if they do not match.

```blocks3
if <(item (1) of [buddy_moves v]) = [dance]> then
switch costume to (dance v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
start sound (you try v)
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
if <(buddy_moves :: list) = (player_moves :: list)> then
say [Well done] for (1) seconds
else
+say [You went wrong. Try again] for (2) seconds
end
```

## Now run your code

Click the **Green Flag** until Code Buddy waves, then click the **wave** button to check that Code Buddy says 'Well done'.

![Code Buddy says Well done.](images/step_12.gif){:width="450px"}
