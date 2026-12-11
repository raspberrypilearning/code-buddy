## Add a you try sound

Record a robot voice for the player's turn.

You're still working on the **code buddy sprite**.

![code buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 1

Open the **Sounds** tab.

![The Sounds tab.](images/sounds-tab.png){:width="450px"}

## Step 2

Record a new sound and say 'You try'.

![The Record option in the Choose a Sound menu.](images/record.png){:width="250px"}

## Step 3

Click **Robot**, then give your sound a name, for example 'you try'.

## Step 4

Click on the **Code** tab.

Add a `start sound`{:class="block3sound"} block and choose your sound.

```blocks3
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
if <(item (1) of [buddy_moves v]) = [wave]> then
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(item (1) of [buddy_moves v]) = [jump]> then
switch costume to (jump v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(item (1) of [buddy_moves v]) = [blink]> then
switch costume to (blink v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
if <(item (1) of [buddy_moves v]) = [dance]> then
switch costume to (dance v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
+start sound (you try v)
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
```

## Now run your code

Click the **Green Flag** to check that your sound plays when Code Buddy says 'You try'.
