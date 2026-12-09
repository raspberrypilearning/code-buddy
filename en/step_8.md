## Wait for your turn

Code Buddy waits until the player clicks a button.

```blocks3
when green flag clicked
forever
say [Watch me!] for (1) seconds
switch costume to (pick random (2) to (5))
set [buddy move v] to (costume [name v])
wait (1) seconds
switch costume to (normal v)
say [Your turn!]
+set [move v] to []
+wait until <not <(move) = []>>
end
```

## Now run your code

Click the **Green Flag**. Code Buddy waits for you to click a button before the next move.
