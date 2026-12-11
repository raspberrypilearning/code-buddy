## Add well done and uh oh sounds

Record a sound for a right answer and a sound for a wrong one.

## Step 1

Click on the **Code Buddy sprite**.

![Code Buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 2

Open the **Sounds** tab.

![The Sounds tab.](images/sounds-tab.png){:width="450px"}

## Step 3

Record a sound for a right answer.

Give it a name, for example 'well done'.

## Step 4

Record a sound for a wrong answer.

Give it a name, for example 'uh oh'.

> [!TIP]
>
> Change your sounds with the buttons under them.
>
> ![The sound editor buttons.](images/edit-sound.png){:width="450px"}

## Step 5

Click on the **Code** tab.

Add a `start sound`{:class="block3sound"} block to each part of the `if else`{:class="block3control"} block and choose your sounds.

```blocks3
if <(buddy_moves :: list) = (player_moves :: list)> then
+start sound (well done v)
say [Well done] for (1) seconds
broadcast (buddy turn v)
else
+start sound (uh oh v)
say [You went wrong. Try again] for (2) seconds
broadcast (start v)
end
```

## Now run your code

Click the **Green Flag** and copy the move to check that your 'well done' sound plays.
