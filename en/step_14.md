## Play the sounds

Play a sound for a right answer and a sound for a wrong answer.

You're still working on the **code buddy sprite**.

![code buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 1

Click on the **Code** tab.

![The Code tab.](images/tab_code.png){:width="250px"}

## Step 2

Add a `start sound`{:class="block3sound"} block to each part of the `if else`{:class="block3control"} block and choose your sounds.

```blocks3
start sound (you try v)
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
if <(buddy_moves :: list) = (player_moves :: list)> then
+start sound (well done v)
say [Well done] for (1) seconds
else
+start sound (uh oh v)
say [You went wrong. Try again] for (2) seconds
end
```

## Now run your code

Click the **Green Flag** and copy the move to check that your well done sound plays.
