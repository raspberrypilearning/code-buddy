## Copy more moves

Code Buddy copies every move.

## Step 1

Click on the **Code Buddy** sprite.

## Step 2

Duplicate the `if`{:class="block3control"} block three times. Change each one to `jump`, `blink` and `dance`.

```blocks3
when green flag clicked
set [move v] to []
switch costume to (normal v)
forever
if <(move) = [wave]> then
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
set [move v] to []
end
+if <(move) = [jump]> then
switch costume to (jump v)
wait (0.5) seconds
switch costume to (normal v)
set [move v] to []
end
+if <(move) = [blink]> then
switch costume to (blink v)
wait (0.5) seconds
switch costume to (normal v)
set [move v] to []
end
+if <(move) = [dance]> then
switch costume to (dance v)
wait (0.5) seconds
switch costume to (normal v)
set [move v] to []
end
end
```

## Now run your code

Click each button. Code Buddy copies the move.
