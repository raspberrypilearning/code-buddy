## Add a you try sound

Record a sound for the player's turn.

You're still working on the **Code Buddy sprite**.

![Code Buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 1

Open the **Sounds** tab.

![The Sounds tab.](images/sounds-tab.png){:width="450px"}

## Step 2

Record a new sound and say 'You try'.

![The Record option in the Choose a Sound menu.](images/record.png){:width="250px"}

## Step 3

Give your sound a name, for example 'you try'.

## Step 4

Click on the **Code** tab.

Add a `start sound`{:class="block3sound"} block and choose your sound.

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
set [accepting moves v] to [1]
+start sound (you try v)
say [You try] for (1) seconds
```

## Now run your code

Click the **Green Flag** to check that your sound plays when Code Buddy says 'You try'.
