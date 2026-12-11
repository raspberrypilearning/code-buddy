## Watch me

Make Code Buddy say 'Watch me' and show a move.

The starter project is open beside these instructions, with the sprite you need.

## Step 1

Click on the **code buddy sprite**.

![code buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 2

Show the normal costume and say 'Watch me' when the **Green Flag** is clicked.

```blocks3
+when green flag clicked
+switch costume to (normal v)
+say [Watch me] for (1) seconds
```

## Step 3

Switch to the wave costume, then wait.

```blocks3
when green flag clicked
switch costume to (normal v)
say [Watch me] for (1) seconds
+switch costume to (wave v)
+wait (0.5) seconds
```

## Step 4

Switch back to the normal costume, then wait.

```blocks3
when green flag clicked
switch costume to (normal v)
say [Watch me] for (1) seconds
switch costume to (wave v)
wait (0.5) seconds
+switch costume to (normal v)
+wait (0.5) seconds
```

## Now run your code

Click the **Green Flag** to check that Code Buddy says 'Watch me', then waves.

![Code Buddy says Watch me, then waves.](images/step_1.gif){:width="450px"}
