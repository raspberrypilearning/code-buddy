## More buttons

Make a button for each move.

You're still working on the **wave sprite**.

![wave sprite](images/wave-sprite.png){:width="100px"}

## Step 1

Right-click on the **wave sprite** and click **duplicate**.

![The duplicate option in the sprite menu.](images/sprite-duplicate.png){:width="250px"}

Do this three times.

## Step 2

Name the new sprites **jump**, **blink** and **dance**.

![jump sprite](images/jump-sprite.png){:width="100px"} ![blink sprite](images/blink-sprite.png){:width="100px"} ![dance sprite](images/dance-sprite.png){:width="100px"}

## Step 3

Change the text on each button to match its name.

## Step 4

Drag the buttons into a row at the bottom of the **Stage**.

## Step 5

In each new button's code, change 'wave' to that button's move.

```blocks3
when this sprite clicked
set size to (100) %
if <<<(accepting moves) = [1]> and <(length of [player_moves v]) < (length of [buddy_moves v])>>> then
add [jump] to [player_moves v]
change size by (10)
play sound (Pop v) until done
change size by (-10)
end
```

## Now run your code

Click the **Green Flag** and copy Code Buddy's move to check that the right move shows in `player_moves`{:class="block3variables"}.

![The four buttons in a row.](images/step_17.gif){:width="450px"}
