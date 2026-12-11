## More moves

Make Code Buddy show each move.

You're still working on the **code buddy sprite**.

![code buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 1

Click the **Costumes** tab to see the moves.

![The Costumes tab.](images/tab_costumes.png){:width="250px"}

> [!TIP]
>
> You can change the moves.
>
> Edit a costume to make the move your own.

## Step 2

Click the **Code** tab.

Right-click on the `if then`{:class="block3control"} block and click **duplicate**.

## Step 3

Add the copy under the first `if then`{:class="block3control"} block.

Change 'wave' to 'jump' in both places.

```blocks3
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
if <(item (1) of [buddy_moves v]) = [wave]> then
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
+if <(item (1) of [buddy_moves v]) = [jump]> then
switch costume to (jump v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
+end
```

## Step 4

Make two more copies for 'blink' and 'dance'.

```blocks3
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
if <(item (1) of [buddy_moves v]) = [wave]> then
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(item (1) of [buddy_moves v]) = [jump]> then
switch costume to (jump v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
+if <(item (1) of [buddy_moves v]) = [blink]> then
switch costume to (blink v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
+end
+if <(item (1) of [buddy_moves v]) = [dance]> then
switch costume to (dance v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
+end
```

## Step 5

Open **Variables** and untick `all_moves`{:class="block3variables"}, so the list does not show on the **Stage**.

## Now run your code

Click the **Green Flag** a few times to check that Code Buddy shows the move in `buddy_moves`{:class="block3variables"}.

![Code Buddy shows the move in buddy_moves.](images/step_7.gif){:width="450px"}
