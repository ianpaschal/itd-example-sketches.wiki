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

           HIGH │     ┌───────────────┐                    ┌─────────────┐
                │     │               │                    │             │
            LOW ├─────┘╶╶╶╶╶╶╶╶╶╶╶╶╶╶╶└────────────────────┘╶╶╶╶╶╶╶╶╶╶╶╶╶└──────

         loop() ├───O───O───O───O───O───O───O───O───O───O───O───O───O───O───O───
                │
        count() ├───────O───O───O───O───────────────────────O───O───O───O───────
```

As you can see, because our user has held down the button for longer than one cycle of `loop()` (which is pretty common since `loop()` runs _very_ fast), each button press runs our `count()` function four times instead of the intended once.

## The Solution
>**Solution Code:** See `handle-buttons.ino` in the main repository.

The solution is relatively simple. Button presses need to be thought of not as an instantaneous event, but as the _change_ in state (on/off).

To do this, we will introduce a new variable, a `bool` called `buttonDown`. This will be equal to either `true` or `false` depending on whether the button is currently pressed. If we add this into our `loop()` where the button's state is read, we can compare it to the button's current state and if they are different, then **we know the user has either pressed or released the button.** You could put the `count()` function either at the start of the press or the end of the press, that's up to you. For most cases, I prefer to put it at the end.

```arduino
void loop() {
  buttonValue = digitalRead( buttonPin );

  // Situation 1: If the button is not pressed and is now being pressed...
  if ( buttonDown == false && buttonValue == HIGH ) {
    // Consider the button pressed:
    buttonDown = true;
    // And perform any start-of-press action:
    // Nothing for now...
  }

  // Situation 2: If button is already pressed and is now no longer pressed...
  if ( buttonDown == true && buttonValue == LOW ) {
    // No longer consider the button pressed:
    buttonDown = false;
    // And perform any end-of-press action:
    count();
  }
}
```

That should do it! You may notice there's actually 2 other situations possible, but they correlate to the "no change" times when the button was not _and_ currently is not pressed, and when the button was _and_ currently is pressed.
