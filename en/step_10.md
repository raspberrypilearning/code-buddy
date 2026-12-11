## Send your move

Add the player's move to the `player_moves`{:class="block3variables"} list.

You're still working on the **Wave sprite**.

![Wave sprite](images/wave-sprite.png){:width="100px"}

Add 'wave' to `player_moves`{:class="block3variables"} when the button is clicked.

```blocks3
when this sprite clicked
set size to (100) %
+add [wave] to [player_moves v]
change size by (10)
play sound (Pop v) until done
change size by (-10)
```

## Now run your code

Click the **Green Flag**, then click **Wave** when Code Buddy says 'You try' to check that Code Buddy says 'Well done' or 'You went wrong.

Try again'.

![Code Buddy says Well done after the Wave button is clicked.](images/step_10.gif){:width="450px"}
