## Remember the move

Store Code Buddy's move in a variable, so you can check it later.

## Step 1

Make a variable called `buddy move`{:class="block3variables"} for all sprites. Untick its checkbox so it does not show on the Stage.

## Step 2

Set `buddy move`{:class="block3variables"} to the name of the costume.

```blocks3
when green flag clicked
forever
say [Watch me!] for (1) seconds
switch costume to (pick random (2) to (5))
+set [buddy move v] to (costume [name v])
wait (1) seconds
switch costume to (normal v)
say [Your turn!]
end
```
