## Send your move

Add 'wave' to `player_moves`{:class="block3variables"} when the player clicks the button.

You're still working on the **wave sprite**.

![wave sprite](images/wave-sprite.png){:width="100px"}

```blocks3
when this sprite clicked
set size to (100) %
+add [wave] to [player_moves v]
change size by (10)
play sound (Pop v) until done
change size by (-10)
```

## Now run your code

Click the **Green Flag**, then click the **wave** button after Code Buddy says 'You try' to check that wave shows in `player_moves`{:class="block3variables"}.

![wave shows in the player_moves list.](images/step_11.gif){:width="450px"}
