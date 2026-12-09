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
set [move v] to [jump]
glide (0.1) secs to x: (-56) y: (-126)
play sound (Pop v) until done
glide (0.1) secs to x: (-55) y: (-125)
```

Update the x and y in both `glide`{:class="block3motion"} blocks for each button's new position.
