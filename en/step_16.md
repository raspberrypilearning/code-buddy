## Only click on your turn

Only add the player's move on their turn.

## Step 1

Click on the **wave sprite**.

![wave sprite](images/wave-sprite.png){:width="100px"}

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

Check that `accepting moves`{:class="block3variables"} is `1`.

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

Drag an `and`{:class="block3operators"} block into the `if then`{:class="block3control"} block.

Move the `equals`{:class="block3operators"} block into its left side.

## Step 5

Check that `player_moves`{:class="block3variables"} is shorter than `buddy_moves`{:class="block3variables"} on the right.

```blocks3
when this sprite clicked
set size to (100) %
if <<<(accepting moves) = [1]> and <(length of [player_moves v]) < (length of [buddy_moves v])>>> then
add [wave] to [player_moves v]
change size by (10)
play sound (Pop v) until done
change size by (-10)
end
```

> [!TIP]
>
> This check stops extra clicks after the player has copied every move.

## Step 6

Open **Variables** and untick `accepting moves`{:class="block3variables"}.

## Now run your code

Click the **Green Flag**, then click the **wave** button while Code Buddy shows a move to check that the button does not change size.

![The wave button does not change size during Code Buddy's turn.](images/step_16.gif){:width="450px"}
