## Add a wave button

Make a button to click when the player copies a wave.

## Step 1

Click **Choose a Sprite**.

![Choosing a sprite.](images/sprite-choose.png){:width="250px"}

## Step 2

Type 'button' into the search bar and choose **Button3**.

![The search bar.](images/searchbox.png){:width="250px"}

## Step 3

Click the **Costumes** tab.

Use the **Text** tool to write 'Wave' on the button.

## Step 4

Name the sprite **wave**.

![The sprite name box.](images/rename.png){:width="250px"}

## Step 5

Drag the button to the bottom left of the **Stage**.

## Step 6

Click on the **Code** tab.

Set the size to `100` and make it 'not draggable' when the **Green Flag** is clicked.

```blocks3
+when green flag clicked
+set size to (100) %
+set drag mode [not draggable v]
```

## Step 7

Make the button bigger when it is clicked.

```blocks3
+when this sprite clicked
+set size to (100) %
+change size by (10)
```

## Step 8

Play its sound, then make it smaller again.

```blocks3
when this sprite clicked
set size to (100) %
change size by (10)
+play sound (Pop v) until done
+change size by (-10)
```

## Now run your code

Click on the **wave** button to check that it gets bigger and plays a sound.

![The wave button gets bigger when it is clicked.](images/step_10.gif){:width="450px"}
