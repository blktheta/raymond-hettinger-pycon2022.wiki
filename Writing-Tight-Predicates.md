# Writing Tight Predicates
A **predicate** is any function or expression that returns `True` or `False`. Ultimately, every test assertion is simply a predicate.

What you want is to have predicates express the test assertion as clearly and plainly as possible.

For simple test conditions like `assert cube(10) == 100`, this is effortless. For more complex test conditions, we need the fll power of Python.

## Python Tools for Writing Elegant Tests
High level Python makes it possible to express big ideas with only a little code.

### Boolean Operations
Some if-elif chains can be replaced with the short-circuiting `and` and `or`:
```python
if a:
    if b:
        ...

a and b
```

Chains of `and` and `or` can sometimes be expressed using `any()` and `all()`:
```python
a and b and c and d

all([a, b, c, d])
```

```python
a or b or c or d

any([a, b, c, d])
```

### Set Operations
Many complex data relationships can be expressed elegantly sing `set()` operations:
- *membership*: `element in someset`
- *union*: combine two sets
- *intersection*: elements that are in both sets
- *difference*: sometimes called "complement"
- *subset*: everything in the first set is also in the second
- *superset*: everything in the second set is also in the first
- *isdisjoint*: datasets are non-overlapping

Except for `isdisjoint()`, all of these operations also apply to `Counter()` which is used for "multiset" operations:
```python
colors_needed = Counter(['red', 'green', 'red'])
colors_available = Counter(red=3, blue=4, green=1, black=3)
colors_needed <= colors_available    # True
```

### List Comprehensions and Generator Expressions
Data collected in a list can often be expressed in a list comprehension:
```python
squares = []
for x in range(10):
    s = x * x
    squares.append(s)
```

```python
squares = [x * x for x in range(10)]
```

If the data is consumed right away, then the square brackets can be dropped and a more memory efficient generator expression can be used instead.
```python
sum(x * x for x in range(10))
```

### Functional Programming
The `map()` tool can rapidly apply a function over and over again to incoming data:
```python
list(map(ord, 'Python'))    # [80, 121, 116, 104, 111, 110]
```

### Reducers
There are a number of functions that "reduce" a pile of data to a single value:
- all()
- any()
- len()
- sum()
- min()
- max()
- mean()
- median()
- mode()*
- data[0]
- data[-1]

*The `mode()` function is often forgotten, but it is very good at finding dominant values. Think of is as a vote counter:
```python
mode([True, False, False, True, False, True, False, False, True])    # False
```

### Combinatoric Itertools
These tools are excellent for generating test inputs.

**Cartesion products** are helpful for generating all possible test parameters for a function:
```python
filenames = ['file1.txt', 'file2.txt']
modes = ['r', 'w', 'a']
encodings = ['utf-8', None, 'latin-1']

pprint(list(product(filenames, modes, encodings)))
"""
[('file1.txt', 'r', 'utf-8'),
 ('file1.txt', 'r', None),
 ('file1.txt', 'r', 'latin-1'),
 ('file1.txt', 'w', 'utf-8'),
 ('file1.txt', 'w', None),
 ('file1.txt', 'w', 'latin-1'),
 ('file1.txt', 'a', 'utf-8'),
 ('file1.txt', 'a', None),
 ('file1.txt', 'a', 'latin-1'),
 ('file2.txt', 'r', 'utf-8'),
 ('file2.txt', 'r', None),
 ('file2.txt', 'r', 'latin-1'),
 ('file2.txt', 'w', 'utf-8'),
 ('file2.txt', 'w', None),
 ('file2.txt', 'w', 'latin-1'),
 ('file2.txt', 'a', 'utf-8'),
 ('file2.txt', 'a', None),
 ('file2.txt', 'a', 'latin-1')]
"""
```

**Permutations** are useful for exploring all possible orderings of some user action:
```python
actions = ['press play', 'press stop', 'press eject', 'press rewind']

pprint(list(permutations(actions)))
"""
[('press play', 'press stop', 'press eject', 'press rewind'),
 ('press play', 'press stop', 'press rewind', 'press eject'),
 ('press play', 'press eject', 'press stop', 'press rewind'),
 ('press play', 'press eject', 'press rewind', 'press stop'),
 ('press play', 'press rewind', 'press stop', 'press eject'),
 ('press play', 'press rewind', 'press eject', 'press stop'),
 ('press stop', 'press play', 'press eject', 'press rewind'),
 ('press stop', 'press play', 'press rewind', 'press eject'),
 ('press stop', 'press eject', 'press play', 'press rewind'),
 ('press stop', 'press eject', 'press rewind', 'press play'),
 ('press stop', 'press rewind', 'press play', 'press eject'),
 ('press stop', 'press rewind', 'press eject', 'press play'),
 ('press eject', 'press play', 'press stop', 'press rewind'),
 ('press eject', 'press play', 'press rewind', 'press stop'),
 ('press eject', 'press stop', 'press play', 'press rewind'),
 ('press eject', 'press stop', 'press rewind', 'press play'),
 ('press eject', 'press rewind', 'press play', 'press stop'),
 ('press eject', 'press rewind', 'press stop', 'press play'),
 ('press rewind', 'press play', 'press stop', 'press eject'),
 ('press rewind', 'press play', 'press eject', 'press stop'),
 ('press rewind', 'press stop', 'press play', 'press eject'),
 ('press rewind', 'press stop', 'press eject', 'press play'),
 ('press rewind', 'press eject', 'press play', 'press stop'),
 ('press rewind', 'press eject', 'press stop', 'press play')]
"""
```

**Combinations** are used when order does not matter:
```python
colors = ['red', 'orange', 'yellow', 'green', 'blue']

pprint(list(combinations(colors, 3)))
"""
[('red', 'orange', 'yellow'),
 ('red', 'orange', 'green'),
 ('red', 'orange', 'blue'),
 ('red', 'yellow', 'green'),
 ('red', 'yellow', 'blue'),
 ('red', 'green', 'blue'),
 ('orange', 'yellow', 'green'),
 ('orange', 'yellow', 'blue'),
 ('orange', 'green', 'blue'),
 ('yellow', 'green', 'blue')]
"""
```

Here is the recipe for `powerset()`:
```python
def powerset(iterable):
    """powerset([1, 2, 3]) -> () (1,) (2,) (3,) (1,2) (1,3) (2,3) (1,2,3)"""
    s = list(iterable)
    return chain.from_iterable(combinations(s, r) for r in range(len(s)+1))
```

The `powerset()` function is useful for generating all possible groupings:
```python
users = ['adam', 'beth', 'cindy', 'dave']

pprint(list(powerset(users)))
"""
[(),
 ('adam',),
 ('beth',),
 ('cindy',),
 ('dave',),
 ('adam', 'beth'),
 ('adam', 'cindy'),
 ('adam', 'dave'),
 ('beth', 'cindy'),
 ('beth', 'dave'),
 ('cindy', 'dave'),
 ('adam', 'beth', 'cindy'),
 ('adam', 'beth', 'dave'),
 ('adam', 'cindy', 'dave'),
 ('beth', 'cindy', 'dave'),
 ('adam', 'beth', 'cindy', 'dave')]
"""
```

### Converting Exceptions to Values
This recipe is helpful when testing that two APIs have the sme behaviour including exceptions raised:
```python
def capture(func, *args, **kwargs):
    """Return a tuple with the returned exception and value."""
    try:
        return [None, func(*args, **kwargs)]
    except Exception as e:
        return [type(e), None]
```

For example, here is how we would compare two implementations of a `log()` function:
```python
for x in (-10, -1, 0, 0.2, 100, float('Inf'), float('Nan'), 'hello'):
    assert capture(log, x) == capture(altlog, x)
```