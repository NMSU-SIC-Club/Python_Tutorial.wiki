# Using Functions
Many functions are familiar at this point.  They all end with parenthesis `()` and take zero or more comma-separated arguments/parameters:
``` Python
x = 2
print("x: ", x)  # x: 2
y = str(x)
print(y + y)     # 22
```

# Defining Functions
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

# Documentation
## Descriptions
It's (very) good practice to add a blurb about your function.  IDEs can make use of the extra info to report that to other programmers (or just back to you).  Note the use of triple-double quotes (`"""`) and not triple-single quotes (`'''`)
``` Python
def foobar(value):
    """
    This is a toy example for expressing the result of a condition
    :param value: the value to check
    :returns: a string representation of the sign of the value
    """
    if value >= 0:
        return 'positive'
    else
        return 'negative'
```

## Defaults
You can also assign default values to any parameter.  This also makes them optional, allowing you to ignore them if you want.  If you have multiple default parameters, you can access the ones you want to use by using the variable in the function call.  **Note**: every parameter that doesn't have a default value must be supplied.
``` Python
def foo(x, y = 3, z = 4):
    if x == 0:
        print(y)
    else:
        print(z)

foo(0)        # prints 3
foo(3, z = 9) # prints 9 
foo(0, 8, 11) # prints 8
```

## Types
With Python 3, you can add metadata to tell IDEs what types you expect for function arguments and returns.  This is incredibly helpful when using an IDE, as you can now get suggestions and warnings around specific type usage
``` Python
def foobar(value: int) -> str:
    if value >= 0:
        return 'worth it'
    else
        return 'not worth it'

def bazbar(value: float) -> str or None:
    if value >= 0.5:
        return 'worth it'
    else
        return None
```

# Lambda Expressions
Lambda expressions are simple short functions intended to be used are arguments to other functions.  Since functions in python can be saved to and called from variables, this is a handy way of keeping work short and concise.  However, I recommend to only use them when they are actually needed and document your intentions when you do use them with comments
``` Python 
nums = range(6)
for square in map(lambda x: x * x, nums):  # where 'lambda x: x * x' is the lambda function
    print(square)
# prints (one per line): 0 1 4 9 16 25
```

# Passing tuples to functions
Function parameters can also be satisfied with a single tuple using the `*` operator.  Like lambdas, this should be used sparingly.
``` Python
def foo(x, y = 3, z = 4):
    if x == 0:
        print(y)
    else:
        print(z)

args = (0, 11, 7)
foo(*args) # prints 11
```