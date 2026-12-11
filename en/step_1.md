## Watch me

Send messages to start the game and begin Code Buddy's turn.

The starter project is open beside these instructions, with the sprite you need.

## Step 1

Click on the **Code Buddy sprite**.

![Code Buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 2

Send a new message called `start`{:class="block3events"} when the **Green Flag** is clicked.

```blocks3
+when green flag clicked
+broadcast (start v)
```

> [!TIP]
>
> Click the drop-down and choose **New message**.
>
> ![The broadcast drop-down with New message.](images/new-message.png){:width="450px"}

## Step 3

When the game starts, show the normal costume.

Then send a new message called `buddy turn`{:class="block3events"}.

```blocks3
+when I receive [start v]
+switch costume to (normal v)
+broadcast (buddy turn v)
```

## Step 4

Make Code Buddy say 'Watch me' on its turn.

```blocks3
+when I receive [buddy turn v]
+wait (0.1) seconds
+say [Watch me] for (1) seconds
```

## Now run your code

Click the **Green Flag** to check that Code Buddy says 'Watch me'.

![Code Buddy says Watch me.](images/step_1.gif){:width="450px"}
