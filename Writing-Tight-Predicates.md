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


