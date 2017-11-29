In ITD, you will likely not need to be able to read or count in binary, but knowing how numbers are stored on computers can be very helpful.

Two cases in ITD were you may encounter the quirks of digital numbers are:

> 1. When you are working with analog inputs and outputs on Arduino, you'll notice that the Arduino accepts **10-bit** values, and outputs **8-bit** values. These are 0 to 1023 (1024 values) and 0 to 255 (256 values) respectively. Why these numbers, and why is a 10-bit number 4 times as large as an 8-bit number?

> 2. If you are trying to keep track of time in your Arduino program, you're probably using the `millis()` function, which returns the number of milliseconds since the Arduino started its program. If you try to store the value as an `int`, you'll notice that it "rolls over" or resets after reaching `65535`. How come?

# Base-10 vs. Base-2 Numbers

## Normal Numbers
The numbers we use on a daily basis are **base-10** numbers. This is because we have 10 possible characters/values we can use for each digit in the number (0 to 9). When we have used all 10 values (if you count from 0 to 9), we increment the next digit to the left, and start over at the first position. Imagine the number 9, stored as eight digits (`00000009`):

```
Digits:   ... [0] [0] [0] [0] [0] [0] [0] [9]
Position: ...  8   7   6   5   4   3   2   1 
```

Since 9 is the highest value we can write, increasing it again causes position 1 to reset to 0, and increment position 2 by 1. It will then look like this:

```
Digits:   ... [0] [0] [0] [0] [0] [0] [1] [0]
Position: ...  8   7   6   5   4   3   2   1 
```

This is how our number system works, allowing us to write any value from 0 to 100, or 1.000, or 1.000.000.000.

## Digital Numbers
Digital numbers behave just like normal numbers in that we slowly work from right to left, increasing each digit when we run out of values. The difference is that digital circuits only use "high" and "low" voltage in their wires, so they have only two values (0 and 1) instead of ten (0 to 9).

The result is that each position in the number is not *ten* times larger than the position to it's right, but *two* times bigger. This is why digital numbers are called **base-2**. Below is an example of how "normal" numbers are written in binary:

```
Position: ...  8   7   6   5   4   3   2   1 
-------------------------------------------------
Digits:   ... [0] [0] [0] [0] [0] [0] [0] [0] = 0
              [0] [0] [0] [0] [0] [0] [0] [1] = 1
```
Note here, that just like with normal numbers, since we're out of possible values, we move over one position to the left, and reset the right most value:

```
              [0] [0] [0] [0] [0] [0] [1] [0] = 2
              [0] [0] [0] [0] [0] [0] [1] [1] = 3
              [0] [0] [0] [0] [0] [1] [0] [0] = 4
              [0] [0] [0] [0] [0] [1] [0] [1] = 5
              [0] [0] [0] [0] [0] [1] [1] [0] = 6
```

Each "bit" (a small piece of data) is a single position in our number. So an 8-bit number has eight positions, just like the example above. But since there's only two possible values, it has a maximum value of `2^8`, or 256. This answers Question 1 (above): an 8-bit number has 256 possible values (0 to 255), while a 10-bit number has `2^10`, or 1024 values (0 to 1023).

To put it more simply, in base-10 numbers when you add another position, the new number can be 10 times as large (i.e. 1000, 4 positions, is 10 times larger than 100, 3 positions). In base-2 numbers, the new number can be 2 times as large (i.e. 512, 9 positions, is 2 times larger than 256, 8 positions).

To be continued...