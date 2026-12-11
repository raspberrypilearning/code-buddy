## Add more moves

Give Code Buddy a move for each costume.

You're still working on the **Code Buddy sprite**.

![Code Buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 1

Click the **Costumes** tab to see the moves.

![The Costumes tab.](images/tab_costumes.png){:width="250px"}

> [!TIP]
>
> You can draw your own moves.

Add a costume for each one.

## Step 2

Click the **Code** tab.

Right-click on the `if then`{:class="block3control"} block and click **duplicate**.

Add the copy under the first `if then`{:class="block3control"} block.

## Step 3

Change 'wave' to 'dance' in both places.

```blocks3
define perform_move (move)
if <(move :: custom-arg) = [wave]> then
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
+if <(move :: custom-arg) = [dance]> then
switch costume to (dance v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
+end
```

## Step 4

Duplicate the `if then`{:class="block3control"} block again for 'jump' and 'blink'.

```blocks3
define perform_move (move)
if <(move :: custom-arg) = [wave]> then
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(move :: custom-arg) = [dance]> then
switch costume to (dance v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
+if <(move :: custom-arg) = [jump]> then
switch costume to (jump v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
+end
+if <(move :: custom-arg) = [blink]> then
switch costume to (blink v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
+end
```

## Now run your code

Type 'dance' into `perform_move`{:class="block3myblocks"} and click the **Green Flag** to check that Code Buddy dances.

![Code Buddy dances.](images/step_5.gif){:width="450px"}
