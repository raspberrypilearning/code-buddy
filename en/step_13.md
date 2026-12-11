## Click on your turn

Only add the player's move on their turn.

## Step 1

Click on the **Wave sprite**.

![Wave sprite](images/wave-sprite.png){:width="100px"}

## Step 2

Add an `if then`{:class="block3control"} block around the blocks under `set size to`{:class="block3looks"}.

```blocks3
when this sprite clicked
set size to (100) %
+if <> then
add [wave] to [player_moves v]
change size by (10)
play sound (Pop v) until done
change size by (-10)
+end
```

## Step 3

Check if `accepting moves`{:class="block3variables"} is `1`.

```blocks3
when this sprite clicked
set size to (100) %
if <(accepting moves) = [1]> then
add [wave] to [player_moves v]
change size by (10)
play sound (Pop v) until done
change size by (-10)
end
```

## Step 4

Use an `and`{:class="block3operators"} block to also check that the player has moves left to copy.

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

## Now run your code

Click the **Green Flag**, then click **Wave** while Code Buddy shows its moves to check that the button does not change size.

![The Wave button does not change size during Code Buddy's turn.](images/step_13.gif){:width="450px"}
