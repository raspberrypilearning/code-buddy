## Do the move

Code Buddy shows the move it picked.

You're still working on the **code buddy sprite**.

![code buddy sprite](images/code-buddy-sprite.png){:width="100px"}

## Step 1

Add an `if then`{:class="block3control"} block around the wave blocks.

```blocks3
when green flag clicked
switch costume to (normal v)
delete all of [buddy_moves v]
delete all of [all_moves v]
add [wave] to [all_moves v]
add [jump] to [all_moves v]
add [blink] to [all_moves v]
add [dance] to [all_moves v]
start sound (watch me v)
say [Watch me] for (1) seconds
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
+if <> then
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
+end
```

## Step 2

Drag an `equals`{:class="block3operators"} block into the `if then`{:class="block3control"} block.

Put an `item of`{:class="block3variables"} block set to `buddy_moves`{:class="block3variables"} on the left.

Type 'wave' on the right.

```blocks3
when green flag clicked
switch costume to (normal v)
delete all of [buddy_moves v]
delete all of [all_moves v]
add [wave] to [all_moves v]
add [jump] to [all_moves v]
add [blink] to [all_moves v]
add [dance] to [all_moves v]
start sound (watch me v)
say [Watch me] for (1) seconds
add (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) to [buddy_moves v]
if <(item (1) of [buddy_moves v]) = [wave]> then
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
```

## Now run your code

Click the **Green Flag** until `buddy_moves`{:class="block3variables"} shows wave, to check that Code Buddy waves.

![Code Buddy waves when buddy_moves shows wave.](images/step_6.gif){:width="450px"}

> [!TIP]
>
> When `buddy_moves`{:class="block3variables"} shows a different move, Code Buddy stays still.
