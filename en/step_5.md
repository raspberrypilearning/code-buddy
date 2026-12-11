## Pick a random move

Code Buddy picks one move from the list.

You're still working on the **code buddy sprite**.

![code buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 1

Make another list called `buddy_moves`{:class="block3variables"}, for all sprites.

## Step 2

Empty `buddy_moves`{:class="block3variables"} when the **Green Flag** is clicked.

```blocks3
when green flag clicked
switch costume to (normal v)
+delete all of [buddy_moves v]
delete all of [all_moves v]
add [wave] to [all_moves v]
add [jump] to [all_moves v]
add [blink] to [all_moves v]
add [dance] to [all_moves v]
start sound (watch me v)
say [Watch me] for (1) seconds
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
```

## Step 3

Add the first move from `all_moves`{:class="block3variables"} to `buddy_moves`{:class="block3variables"}, after Code Buddy says 'Watch me'.

```blocks3
when green flag clicked
switch costume to (normal v)
delete all of [buddy_moves v]
delete all of [all_moves v]
add [wave] to [all_moves v]
add [jump] to [all_moves v]
add [blink] to [all_moves v]
add [dance] to [all_moves v]
start sound (watch me v)
say [Watch me] for (1) seconds
+add (item (1) of [all_moves v]) to [buddy_moves v]
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
```

## Step 4

Change the `1` to a random number from `1` to `4`.

```blocks3
when green flag clicked
switch costume to (normal v)
delete all of [buddy_moves v]
delete all of [all_moves v]
add [wave] to [all_moves v]
add [jump] to [all_moves v]
add [blink] to [all_moves v]
add [dance] to [all_moves v]
start sound (watch me v)
say [Watch me] for (1) seconds
add (item (pick random (1) to (4)) of [all_moves v]) to [buddy_moves v]
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
```

## Step 5

Replace the `4` with a `length of`{:class="block3variables"} block set to `all_moves`{:class="block3variables"}.

```blocks3
when green flag clicked
switch costume to (normal v)
delete all of [buddy_moves v]
delete all of [all_moves v]
add [wave] to [all_moves v]
add [jump] to [all_moves v]
add [blink] to [all_moves v]
add [dance] to [all_moves v]
start sound (watch me v)
say [Watch me] for (1) seconds
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
```

## Now run your code

Click the **Green Flag** a few times to check that a different move shows in `buddy_moves`{:class="block3variables"}.

![A random move shows in the buddy_moves list.](images/step_5.gif){:width="450px"}

> [!TIP]
>
> The length of the list is the number of moves in it.
>
> Using it here means you can add more moves without changing this block.
