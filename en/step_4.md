## Press the button

When the player clicks the button, it moves down a little and pops.

## Step 1

Make a variable called `move`{:class="block3variables"} for all sprites. Untick its checkbox.

## Step 2

Set `move`{:class="block3variables"} to `wave` when the button is clicked. Then make the button move down and back up.

```blocks3
when this sprite clicked
set [move v] to [wave]
glide (0.1) secs to x: (-166) y: (-126)
play sound (Pop v) until done
glide (0.1) secs to x: (-165) y: (-125)
```

The `glide`{:class="block3motion"} block fills in the button's position. Take 1 away from x and y in the first glide.

## Now run your code

Click the **Wave** button. It moves down and pops.
