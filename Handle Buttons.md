**Level:** Simple

**Authors:** Ian Paschal (ianpaschal)

**License:** Apache License 2.0

---

## Introduction
We use buttons a lot when designing interfaces and products. In the digital world we tend to think of them as "firing a signal" but in the physical world they are switches with "on" and "off" states. This means handling their input is not as straight forward as you might expect.

>**Note:** Just need the code? You'll find it in `handle-buttons.ino`. But beware, it's a good idea to read through this so that you can better adapt the code to your prototype.

## The Problem
Since a button is actually a switch, when it is pressed, it continuously sends an "on" (or in Arduino `HIGH`) signal. This can be a problem if you handle it like this in your main loop:

```c++
void loop() {
  // If button is pressed, increase press counter by 1:
  if ( digitalRead( buttonPin ) == HIGH ) {
		count();
  }
}
void count() {
	if (buttonPresses == maxPresses ) {
		buttonPresses = 0; // Reset.
	} else {
		buttonPresses++;
	}
}
```

The problem is that our loop function runs very fast, and in the course of just one "press" of the button by the user, the button might be "on" for several iterations of the main loop.

The time graph below illustrates this. The upper part shows the button's signal to the Arduino (`LOW` or `HIGH`) over time. The lower part shows the moments when the `loop()` and `count()` functions run (the "O" character).

```
           TIME │>>

           High │     ┌───────────────┐                    ┌─────────────┐
                │     │               │                    │             │
            Low ├─────┘╶╶╶╶╶╶╶╶╶╶╶╶╶╶╶└────────────────────┘╶╶╶╶╶╶╶╶╶╶╶╶╶└──────

         loop() ├───O───O───O───O───O───O───O───O───O───O───O───O───O───O───O───
                │
        count() ├───────O───O───O───O───────────────────────O───O───O───O───────
```

As you can see, because our user has held down the button for longer than one cycle of `loop()` (which is pretty common since `loop()` runs _very_ fast), each button press runs our `count()` function four times instead of the intended once.

## The Solution
>**Solution Code:** See `handle-buttons.ino` in the main repository.
