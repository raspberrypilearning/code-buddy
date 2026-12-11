## Keep score

Count how many rounds the player gets right.

You're still working on the **code buddy sprite**.

![code buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 1

Make a variable called `score`{:class="block3variables"}, for all sprites.

![The Make a Variable button in Scratch.](images/make-a-variable.png){:width="250px"}

## Step 2

Set `score`{:class="block3variables"} to `0` when the game starts.

```blocks3
when I receive [start v]
set [accepting moves v] to [0]
switch costume to (normal v)
delete all of [player_moves v]
delete all of [buddy_moves v]
delete all of [all_moves v]
add [wave] to [all_moves v]
add [jump] to [all_moves v]
add [blink] to [all_moves v]
add [dance] to [all_moves v]
+set [score v] to [0]
broadcast (buddy turn v)
```

## Step 3

Add `1` to `score`{:class="block3variables"} when the moves match.

```blocks3
if <(buddy_moves :: list) = (player_moves :: list)> then
+change [score v] by (1)
start sound (well done v)
say [Well done] for (1) seconds
broadcast (buddy turn v)
else
start sound (uh oh v)
say [You went wrong. Try again] for (2) seconds
broadcast (start v)
end
```

## Step 4

Say the score when the player goes wrong.

```blocks3
if <(buddy_moves :: list) = (player_moves :: list)> then
change [score v] by (1)
start sound (well done v)
say [Well done] for (1) seconds
broadcast (buddy turn v)
else
start sound (uh oh v)
say [You went wrong. Try again] for (2) seconds
+say (join [Your score was ] (score)) for (2) seconds
broadcast (start v)
end
```

## Step 5

Open **Variables** and untick `score`{:class="block3variables"}.

## Now run your code

Click the **Green Flag** and play until you go wrong to check that Code Buddy says your score.

![Code Buddy says the score.](images/step_22.gif){:width="450px"}
