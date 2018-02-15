# While Loops
`while` loops are basic loops that run until their given condition is satisfied.  Like `if` statements, they require a condition, a colon, and indentation for internal code
``` Python
x = 0
output = ""
while x < 6:
    output += " " + str(x)
    x += 1

print(output)  # 0 1 2 3 4 5
```
It's not very often you will need a while loop.  If you can use a `for` loop, then you should, especially since while loops are more prone to running infinitely (that is, the exit condition may accidentally never be satisfied)

# For Loops
`for` loops iterate through a collection of some kind and operate over each element.  The most common is to create from the `range()` function, creates range objects for numbers within given parameters.  Specifically, each iteration of a `range` object returns a new number with a given range.
``` Python
output = ""
for i in range(6):
    output += " " + str(i)

print(output)  # 0 1 2 3 4 5
```

Iteration also works any iterable object, which includes collections of all types, strings, byte arrays, etc.
Note that the variable used in the loop can be whatever you want

``` Python
data = [5.6, 2.3, 7.9]
for data_point in data:
    print(data_point)
# prints (one per line): 5.6 2.3 7.9

for c in "cat":
    print(c)
# prints (one per line): c a t
```

For loops are also common for initializing data in lists:
``` Python
data = [3 * i for i in range(6)]
print(data)                     # [0, 3, 6, 9, 12, 15]
data = [3 * i for i in range(6) if i % 2 == 0]  # if i is even
print(data)                     # [0, 6, 12]
high_vals = [d for d in data if d > 5]
print(high_vals)                # [6, 12]
```