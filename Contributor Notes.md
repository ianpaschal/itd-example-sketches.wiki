
## Contents


## Code Syntax
### References
Variables and functions should use tick marks to indicate they are a reference to to code.

**Bad:** loop()

**Bad:** "loop"

**Good:** `loop()`

### Tabs & Spaces
Although tabs should be used in the actual `.ino` sketch files, because of the use of code blocks for drawing time graphs (see below), spaces should be used in Wiki files. This way the graphs' sizing can be more finely controlled. Although it's possible for use tabs in code examples and spaces in time graphs, it's easier if the entire `.md` file can be formatted with spaces.

### Code Blocks
Code blocks should be placed in triple tick marks with the `arduino` language declaration:

	```arduino
		// Example code here...
	```

## Time Graphs
Time graphs should be code blocks 80 characters wide. The first 16 characters are devoted to label spaces, and the 17th character is the beginning of the graph. Use ASCI box characters, not m-dashes (`–`) and vertical bars (`|`).

Example:
```
           TIME │>>

           HIGH │     ┌───────────────┐                    ┌─────────────┐
                │     │               │                    │             │
            LOW ├─────┘╶╶╶╶╶╶╶╶╶╶╶╶╶╶╶└────────────────────┘╶╶╶╶╶╶╶╶╶╶╶╶╶└──────

         loop() ├───O───O───O───O───O───O───O───O───O───O───O───O───O───O───O───
                │
        count() ├───────O───O───O───O───────────────────────O───O───O───O───────
```
