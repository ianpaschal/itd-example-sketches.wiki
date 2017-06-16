**Level:** Intermediate

**Authors:** Ian Paschal (ianpaschal)

**License:** Apache License 2.0

---

## Introduction
Imagine we want to run some code EXACTLY every _x_ milliseconds. How can we achieve this? Using Arduino's `delay()` function is not ideal, since it actually stops the Arduino from executing _any_ code for the delay time. This is a big problem if you want your Arduino to still do _something_ while waiting. There's a simple solution to this (see the example `measuring-time.ino`), but that solution has its own problems explained below.

>**Note:** Just need the code? You'll find it in `high-performance-timing.ino`. But beware, it's a good idea to read through this so that you can better adapt the code to your prototype.

## The Problem
The Arduino `main()` function loops continuously, back to back, as fast as it can. But that also means that if your code has some conditionals (`if {} else {}` statements), sometimes the loop will take longer or shorter to complete. Suppose you have a conditional which if true causes your Arduino to do lots of things, and if false, just sit idle. The loops where the conditional is true will take longer to execute and the loop will be longer.

The tick marks represent the time at which the main loop is run.

```
           TIME │>>

         loop() ├──────O─────O────O────────O─────O──────O─────O────O─────────O──

                ^      ^     ^    ^        ^     ^      ^
                0ms    18ms  15ms 12ms     21ms  15ms   18ms
```

The simple solution to make something happen every, for example, 50ms is to have a variable called `lastTime`. Each loop, we use the built-in `millis()` function to get the total amount of time the program has been running and subtract 'lastTime' from it. If the difference is 50 or more, then 50ms must have passed. Here's what that code looks like:

```c++
long lastTime = 0;
void loop() {
  long now = millis();
  if ( now - lastTime >= 50 ) {
    timed(); // Do something...
    lastTime = now;
  }
}
```

This works pretty well for many cases, but it does have one pitfall. If your sketch takes ~16ms to loop each loop, then on the 4th loop, `millis()` will return `48` (not enough to trigger). On the next loop, it will return `64`, which is 14ms more than we want! 14ms is extremely small and often invisible, but it does mean our loop ran 28% longer than we want. In some applications this is actually visible (for example, causing a fading LED to flicker).

Let's look at the timeline above again. Let's say we want to execute every 20ms.

```
           TIME │>>

Timed function execution:
Ideal:   |-------|-------|-------|-------|-------|
Reality: |------------|-------------|------------|

Loop():  |------|-----|----|--------|-----|------|
         ^      ^     ^    ^        ^     ^      ^
         Start  18ms  33ms 45ms     66ms  81ms   18ms
```

On the second loop, at 18ms, the time difference since the initial loop is not 20, so our timed function does not execute. On the third loop, we're at 33 so our timed loop does execute, but 13ms late. We reset lastTime to be 33ms. The next loops is 12ms later so again the difference is not enough to trigger our timed function meaning we have to wait until 5th loop at 66ms. **By this point we are already more than an entire loop behind what we want.** Yuck.

## The Solution
the title of this example is "High Performance Timing".



This can be further improved by breaking apart "analog" and "digital" functions. For example, fading a LED might be an analog function which happens continuously, whereas checking a sensor for input might be a digital function which happens at a fixed interval.
