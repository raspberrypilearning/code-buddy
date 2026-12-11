## Add a wave button

Make a button the player clicks to copy a wave.

## Step 1

Click **Choose a Sprite**.

![Choosing a sprite.](images/sprite-choose.png){:width="250px"}

## Step 2

Type 'button' into the search bar and choose **Button3**.

![The search bar.](images/searchbox.png){:width="300px"}

## Step 3

Click the **Costumes** tab.

Use the **Text** tool to write 'Wave' on the button.

## Step 4

Name the sprite **Wave**.

![The sprite name box.](images/rename.png){:width="300px"}

Drag it to the bottom left of the **Stage**.

## Step 5

Click on the **Code** tab.

Set the size to `100` and make it 'not draggable' when the **Green Flag** is clicked.

```blocks3
+when green flag clicked
+set size to (100) %
+set drag mode [not draggable v]
```

## Step 6

When the button is clicked, make it bigger, play the 'Pop' sound, then make it smaller again.

```blocks3
+when this sprite clicked
+set size to (100) %
+change size by (10)
+play sound (Pop v) until done
+change size by (-10)
```

## Now run your code

Click on the **Wave** button to check that it gets bigger and pops.

![The Wave button gets bigger when it is clicked.](images/step_9.gif){:width="450px"}
