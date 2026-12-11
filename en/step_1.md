## Make a move block

Make a block that makes Code Buddy do a move.

The starter project is open beside these instructions, with the **Code Buddy** sprite ready to use.

## Step 1

Click on the **Code Buddy** sprite, then the **Costumes** tab. Each costume is a move: `wave`, `blink`, `jump` and `dance`.

## Step 2

Click on the **Code** tab.

![The Code tab.](images/code-tab.png){:width="450px"}

## Step 3

Click on **My Blocks**, then click **Make a Block**. Name the block `perform_move`.

![The Make a Block button.](images/make-block.png){:width="250px"}

## Step 4

Click **Add an input**, name it `move`, then click **OK**.

## Step 5

When `move`{:class="block3custom"} is `wave`, Code Buddy waves.

```blocks3
define perform_move (move)
if <(move :: custom-arg) = [wave]> then
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
```
