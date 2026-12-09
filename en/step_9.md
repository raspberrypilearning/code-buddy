## Check the move

Check if the player's move matches Code Buddy's move.

```blocks3
when green flag clicked
forever
say [Watch me!] for (1) seconds
switch costume to (pick random (2) to (5))
set [buddy move v] to (costume [name v])
wait (1) seconds
switch costume to (normal v)
say [Your turn!]
set [move v] to []
wait until <not <(move) = []>>
+if <(move) = (buddy move)> then
say [Yes!] for (1) seconds
else
say (join [Oops! I did ] (buddy move))
stop [this script v]
end
end
```

## Now run your code

Copy the move to keep playing. Click the wrong button and Code Buddy tells you the right move.
