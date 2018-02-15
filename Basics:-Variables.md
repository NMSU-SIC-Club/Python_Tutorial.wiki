# What are variables
Variables are basic units of storage.  

You can stuff them with simple numbers, strings, or other types of object values

# Declaring variables
Basic variables can just be declared with a name and a value.  In most cases, this will suffice:
``` Python
x = 7
name = 'Legend'
t3Rr1BleN4me = True
variable_4 = 'This is an even worse name'
```

# Types of Variables
## Primitives
Primitives are as simple as it can get.  No fancy structure to the data; data is plain and simple.
### Numerical Values
There are two major types of numerical values: integers and floating-point

Integers are values like -1, 0, 1, 2, 3, 2

Float values are decimal values like -&#x221e;, -4.3, 1.0, 3.1415, &#x221e;

``` Python
index = 5      # 5
tau = 3.14 * 2 # 6.26
```

You can convert between value types explicitly with the `float()' and `int()' functions, but you don't have to convert them in expressions.  In most cases, using both in the same equation results in a float.  Additionally, 'integer' division has a special operator.

``` Python
explicit = int(tau)    # 6
implicit = tau + index # 11.26
print(5 / 3)           # 1.333
print(5 / 3.0)         # 1.333
print(5 // 3)          # 1
print(5 // 3.0)        # 1.0
```

### Booleans
Booleans are either `True` or `False` (note the capitalization).  They are the result of comparisons, used in conditional operations, etc.
``` Python
python_is_cool = True
activated = False

num_snacks = 40
enough_snacks = num_snacks > 30 # True
got_milk = false                # ERROR, must capitalize boolean names
```

# Strings
Strings are just a bunch of characters.  They are defined using single or double quotes.  They can also be concatenated (joined) with simple 'add' operations.

``` Python
first_name = "Fred"          # 'Fred'
last_name = 'Johns'          # 'Johns'
full_name = first_name + " " + last_name # 'Fred Johns'
```

Most everything has a string conversion.  Conversion needs to be done **before** concatentating with other stings
``` Python
value = 7
str_value = str(value)   # '7'
okay = '00' + str(value) # '007'
bad = '00' + value       # ERROR
```

You can use strings to format outputs using tuples with `str % (values)`:
``` Python
x = 2
y = 5
z = 1
print("x: %d" % x)              # 'x: 2
print("<%d,%d,%d>" % (x, y, z)) # '<2,5,1>'
```

See Formatting Strings for additional info.

## 