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

# Collections
Think of collections as a bunch of values put together.  You can put anything into a collection, and different types of collections work differently.

## Lists
Lists collections are several objects that have definite indexes in the collection.  That is, there is a first-element, last-element, and everything in-between.  You can access these values with index values or via iteration of each element.  
The first element is at index `0` and the last one-less than the size of the list.  You can define and access them using square brackets `[]`

``` Python
data = [2.3, 4.4, -0.8, 11.3]
print(data[0])               # 2.3
print(len(data))             # 4
print(data[3])               # 11.3
```

You can also index lists with negative values.  `-1` starts at the end of a list.
``` Python
print(data[-1])               # 11.3
print(len(data))              # 4
print(data[-4])               # 2.3
```

You can even get subarrays using index ranges, where the start index is included but the last index is not.  These ranges can be left open-ended to extend to list boundaries:
``` Python
print(data[1:3])              # [4.4, -0.8]
print(data[2:])               # [-0.8, 11.3]
print(data[:3])               # [2.3, 4.4, -0.8]
```

Normally, you would not want to add to an existing list, but if you need too, then you can append (add to the end) of a list.  You can also change existing elements
``` Python
empty_list = []
print(len(empty_list))       # 0
empty_list.append("value")
print(empty_list)            # ["value"]
empty_list[0] = 'changed'
print(empty_list)            # ["changed"]
```

## Sets
Sets are collections where each value is considered unique.  That is, you can't have 2 of the same value in a set.  Set's are also considered unordered.  You can only interact with them using set operations or through iteration of the entire set.  Elements of the set must implement the `__hash__()` function, which most built-in types do.  Sets are defined using curly brackets `{}`.

``` Python
my_set = {1, 2, 2, 3}
print(my_set)         # {1,2,3}
mY-set.add(-1)
print(my_set)         # {1,2,3,-1}
mY-set.add(3)
print(my_set)         # {1,2,3,-1}
```

## Tuples
Tuples are like lists, but you cannot add elements to them.  However, you can split and combine tuples to form new tuples.  It is also very common to use tuples to hold multiple values with one variable and split them up later as needed. You can create tuples using parenthesis `()`, but often they are implicitly created without them
``` Python
cylinder = (1.5, 2.0)
height, width = cylinder   # height = 1.5, width = 2.0
sphere = height, width * 2
print(sphere)              # (1.5,4.0)
```
