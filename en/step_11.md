## Add sounds

Give Code Buddy a voice. The sounds are in the **Sounds** tab.

```blocks3
when green flag clicked
forever
+play sound (watch me v)
say [Watch me!] for (1) seconds
switch costume to (pick random (2) to (5))
set [buddy move v] to (costume [name v])
wait (1) seconds
switch costume to (normal v)
+play sound (your turn v)
say [Your turn!]
set [move v] to []
wait until <not <(move) = []>>
if <(move) = (buddy move)> then
+play sound (thats it v)
say [Yes!] for (1) seconds
change [score v] by (1)
else
+play sound (ooopsie v)
say (join [Oops! I did ] (buddy move))
stop [this script v]
end
end
```

> [!TIP]
>
> You can record your own sounds. Click the **Sounds** tab, hover over **Choose a Sound** and click **Record**.

## Now run your code

Play the game. Code Buddy talks to you.
