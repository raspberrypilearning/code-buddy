## Make the button work

Add the player's move to a list when they click the button.

You're still working on the **Wave** sprite.

## Step 1

Make a list called `player_moves`{:class="block3variables"} for all sprites. Untick it.

## Step 2

Make a variable called `accepting moves`{:class="block3variables"} for all sprites. Untick it.

## Step 3

Click on the **Code** tab. Reset the button when the **Green Flag** is clicked.

```blocks3
when green flag clicked
set size to (100) %
set drag mode [not draggable v]
```

## Step 4

When the button is clicked, add `wave` to `player_moves`{:class="block3variables"}. Only do this when it is the player's turn, and they have moves left to copy.

```blocks3
when this sprite clicked
set size to (100) %
if <<(accepting moves) = [1]> and <(length of [player_moves v]) < (length of [buddy_moves v])>> then
add [wave] to [player_moves v]
change size by (10)
play sound (Pop v) until done
change size by (-10)
end
```
