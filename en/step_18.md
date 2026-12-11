## Take turns

After a right answer, Code Buddy has another turn.

## Step 1

Click on the **code buddy sprite**.

![code buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 2

Drag the `start sound`{:class="block3sound"} block, and all the blocks under it, away from the `when green flag clicked`{:class="block3events"} script.

## Step 3

Send a new message called `buddy turn`{:class="block3events"} at the end of the `when green flag clicked`{:class="block3events"} script.

![The broadcast drop-down with New message.](images/new-message.png){:width="450px"}

```blocks3
when green flag clicked
set [accepting moves v] to [0]
switch costume to (normal v)
delete all of [player_moves v]
delete all of [buddy_moves v]
delete all of [all_moves v]
add [wave] to [all_moves v]
add [jump] to [all_moves v]
add [blink] to [all_moves v]
add [dance] to [all_moves v]
+broadcast (buddy turn v)
```

## Step 4

Add a `when I receive`{:class="block3events"} block for `buddy turn`{:class="block3events"} on top of the blocks you moved.

```blocks3
+when I receive [buddy turn v]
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
set [accepting moves v] to [1]
start sound (you try v)
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
set [accepting moves v] to [0]
if <(buddy_moves :: list) = (player_moves :: list)> then
start sound (well done v)
say [Well done] for (1) seconds
else
start sound (uh oh v)
say [You went wrong. Try again] for (2) seconds
end
```

## Step 5

Drag the `set accepting moves to`{:class="block3variables"} block, and all the blocks under it, away from the `buddy turn`{:class="block3events"} script.

Send a new message called `player turn`{:class="block3events"} at the end of the `buddy turn`{:class="block3events"} script.

```blocks3
when I receive [buddy turn v]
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
+broadcast (player turn v)
```

## Step 6

Add a `when I receive`{:class="block3events"} block for `player turn`{:class="block3events"} on top of the blocks you moved.

Empty `player_moves`{:class="block3variables"} at the start of each turn.

```blocks3
+when I receive [player turn v]
+delete all of [player_moves v]
set [accepting moves v] to [1]
start sound (you try v)
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
set [accepting moves v] to [0]
if <(buddy_moves :: list) = (player_moves :: list)> then
start sound (well done v)
say [Well done] for (1) seconds
else
start sound (uh oh v)
say [You went wrong. Try again] for (2) seconds
end
```

## Step 7

Start Code Buddy's next turn when the moves match.

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
set [accepting moves v] to [1]
start sound (you try v)
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
set [accepting moves v] to [0]
if <(buddy_moves :: list) = (player_moves :: list)> then
start sound (well done v)
say [Well done] for (1) seconds
+broadcast (buddy turn v)
else
start sound (uh oh v)
say [You went wrong. Try again] for (2) seconds
end
```

## Now run your code

Click the **Green Flag** and copy the move to check that a second move shows in `buddy_moves`{:class="block3variables"}.

![A second move shows in buddy_moves.](images/step_18.gif){:width="450px"}
