## Add more moves

Give Code Buddy a move for each costume.

You're still working on the **Code Buddy** sprite.

## Step 1

Right-click on the `if`{:class="block3control"} block and click **Duplicate**. Do this three times.

## Step 2

Change each new `if`{:class="block3control"} block to `dance`, `jump` and `blink`.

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
end
+if <(move :: custom-arg) = [jump]> then
switch costume to (jump v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
+if <(move :: custom-arg) = [blink]> then
switch costume to (blink v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
```

> [!TIP]
>
> You can make a move with more than one costume. Draw new costumes, then switch between them in the `if`{:class="block3control"} block.
