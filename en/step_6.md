## Pick a random move

Store the moves in lists, so Code Buddy can pick one at random.

You're still working on the **Code Buddy sprite**.

![Code Buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 1

Click on **Variables**, then click **Make a List**.

![The Make a List button in Scratch.](images/make-a-list.png){:width="250px"}

Name the list `all_moves`{:class="block3variables"} and click **OK**.

## Step 2

Untick the box next to `all_moves`{:class="block3variables"} so the list does not show on the **Stage**.

## Step 3

Empty the list when the game starts, then add each move.

```blocks3
when I receive [start v]
switch costume to (normal v)
+delete all of [all_moves v]
+add [wave] to [all_moves v]
+add [jump] to [all_moves v]
+add [blink] to [all_moves v]
+add [dance] to [all_moves v]
broadcast (buddy turn v)
```

## Step 4

Make another list called `buddy_moves`{:class="block3variables"}.

Untick its box.

## Step 5

Empty `buddy_moves`{:class="block3variables"} when the game starts.

```blocks3
when I receive [start v]
switch costume to (normal v)
+delete all of [buddy_moves v]
delete all of [all_moves v]
```

## Step 6

Add a random move from `all_moves`{:class="block3variables"} to `buddy_moves`{:class="block3variables"}.

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
start sound (watch me v)
say [Watch me] for (1) seconds
+add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
perform_move [wave]
```

## Step 7

Drag an `item of`{:class="block3variables"} block into `perform_move`{:class="block3myblocks"}.

Choose `buddy_moves`{:class="block3variables"}.

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
start sound (watch me v)
say [Watch me] for (1) seconds
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
perform_move (item (1) of [buddy_moves v])
```

## Now run your code

Click the **Green Flag** a few times to check that Code Buddy shows a random move.

![Code Buddy shows a random move.](images/step_6.gif){:width="450px"}
