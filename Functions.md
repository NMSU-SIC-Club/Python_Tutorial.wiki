# Using Functions
Many functions are familiar at this point.  They all end with parenthesis `()` and take zero or more comma-separated arguments/parameters:
``` Python
x = 2
print("x: ", x)  # x: 2
y = str(x)
print(y + y)     # 22
```

You can define your own functions easily using `def` followed by your function name, any number of variable names you want to use as parameters (wrapper in parathesis), a colon, and actual code.  You can generate a result for your function with `return` statements.  These will exit the function after being evaluated, and grant any provided value back to the original caller of your function.

``` Python
def foo():
    return "Hello World"

def bar(baz):
    if baz > 0:
        print(foo() + " and all who inhabit it!")
    else
        print("I want to go home")

bar(-1)  # Hello World and all who inhabit it!
```

