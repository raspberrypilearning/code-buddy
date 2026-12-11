## List the moves

Make a list of the moves Code Buddy can do.

You're still working on the **code buddy sprite**.

![code buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 1

Open **Variables**, then click **Make a List**.

![The Make a List button in Scratch.](images/make-a-list.png){:width="250px"}

## Step 2

Name the list `all_moves`{:class="block3variables"}.

Select **For all sprites**, then click **OK**.

The empty list shows on the **Stage**.

## Step 3

Empty the list when the **Green Flag** is clicked, so it starts with no moves.

```blocks3
when green flag clicked
switch costume to (normal v)
+delete all of [all_moves v]
start sound (watch me v)
say [Watch me] for (1) seconds
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
```

## Step 4

Add each move to the list.

```blocks3
when green flag clicked
switch costume to (normal v)
delete all of [all_moves v]
+add [wave] to [all_moves v]
+add [jump] to [all_moves v]
+add [blink] to [all_moves v]
+add [dance] to [all_moves v]
start sound (watch me v)
say [Watch me] for (1) seconds
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
```

> [!TIP]
>
> Each move has the same name as one of Code Buddy's costumes.

## Now run your code

Click the **Green Flag** to check that the four moves show in the `all_moves`{:class="block3variables"} list on the **Stage**.

![The all_moves list shows wave, jump, blink and dance.](images/step_4.gif){:width="450px"}
