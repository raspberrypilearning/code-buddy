## Keep score

Count how many moves the player gets right.

## Step 1

Make a variable called `score`{:class="block3variables"} for all sprites. Leave its checkbox ticked so the player can see it.

## Step 2

Set `score`{:class="block3variables"} to `0` at the start.

```blocks3
when green flag clicked
+set [score v] to [0]
set [move v] to []
switch costume to (normal v)
```

## Step 3

Add 1 to `score`{:class="block3variables"} for a right move.

```blocks3
if <(move) = (buddy move)> then
say [Yes!] for (1) seconds
+change [score v] by (1)
else
say (join [Oops! I did ] (buddy move))
stop [this script v]
end
```

## Now run your code

Copy Code Buddy's moves. Your score goes up each time you get one right.
