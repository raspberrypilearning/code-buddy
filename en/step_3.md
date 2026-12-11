## Set up the moves

Make lists to store all the moves, and Code Buddy's moves.

You're still working on the **Code Buddy** sprite.

## Step 1

Click on **Variables**, then click **Make a List**.

![The Make a List button in Scratch.](images/make-a-list.png){:width="250px"}

## Step 2

Make a list called `all_moves`{:class="block3variables"} for all sprites. Make another list called `buddy_moves`{:class="block3variables"}.

Untick both lists so they do not show on the Stage.

## Step 3

Send a new message called `start`{:class="block3events"} when the **Green Flag** is clicked.

```blocks3
when green flag clicked
broadcast (start v)
```

> [!TIP]
>
> Click the drop-down and choose **New message**.
>
> ![The broadcast drop-down with New message.](images/new-message.png){:width="450px"}

## Step 4

When the game starts, empty the lists and add each move to `all_moves`{:class="block3variables"}. Then send a new message called `buddy turn`{:class="block3events"}.

```blocks3
when I receive [start v]
switch costume to (normal v)
delete all of [buddy_moves v]
delete all of [all_moves v]
add [wave] to [all_moves v]
add [jump] to [all_moves v]
add [blink] to [all_moves v]
add [dance] to [all_moves v]
broadcast (buddy turn v)
```
