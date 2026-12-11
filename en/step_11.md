## More buttons

Make a button for each move.

## Step 1

Right-click on the **Wave** sprite and click **duplicate**. Do this three times.

## Step 2

Rename the new sprites `Jump`, `Blink` and `Dance`. Change the text on each button to match.

## Step 3

Drag the buttons into a row. In each button's code, change `wave` to the button's move.

```blocks3
when this sprite clicked
set size to (100) %
if <<(accepting moves) = [1]> and <(length of [player_moves v]) < (length of [buddy_moves v])>> then
add [jump] to [player_moves v]
change size by (10)
play sound (Pop v) until done
change size by (-10)
end
```

## Now run your code

Play the game. Copy Code Buddy's moves with all four buttons.
