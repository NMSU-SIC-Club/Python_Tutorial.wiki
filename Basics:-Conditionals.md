# If then Else
More often then not, you will need to use some conditional logic for special cases or basic logic. You can accomplish this using `if`, `elif`, and `else` statements.

``` Python
x, y = ...
if x < 7:
    do_work()
elif x <= 9 or y > 0:
    do_different_work()
elif x == 10 and y > 0:
    do_other_work()
else:
    do_default_work()

always_call_this()
```

Note the use of colons to end each statement and the indentation used for internal code blocks.  **Intendation** is super important in Python (4 spaces = 1 indent).  If those indents were off, this code would not work as intended.  Most IDEs will convert <kdb>Tab</kbd> presses into spaces for you.  

Also, note that only the second will call a function, but the last line (`always_call_this()`) will always be called because it is not part of the conditional.

You can also have embedded conditionals, so long as you keep up with indentation:
``` Python
if x > 7:
    if y < 0:
        print(y)
    else:
        print(x)
else:
    print(0)
```

## Inline If-Else
You can also use `if-else` blocks for short conditional statements.  So:

``` Python
if x > 0:
    z = x
else:
    z = y
```
Can be written as:
``` Python
z = x if x > 0 else y
```
This is particularly useful when using complex statements where conditional values are needed.