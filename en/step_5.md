## Copy the wave

Code Buddy copies the player's move.

## Step 1

Click on the **Code Buddy** sprite.

## Step 2

Add a new script. When `move`{:class="block3variables"} is `wave`, Code Buddy waves.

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
end
```

## Now run your code

Click the **Wave** button. Code Buddy waves.
