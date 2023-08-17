# Basics of Python Unit Testing

## Introduction
- Programming is the art of teaching the computer what to do.
- Testing is the art of making sure those instructions were correct.

Testing involves deciding what the computer is supposed to do. Viewed in that light, testing is the more significant intellectual activity.

"How should I do something?" is subordinate to "What dhould I do?"

## Unit Testing Basics
Testing tools start small, but tend to grow and grow.

You can get by with jst three kinds of assertions:
```python
assertEqual(pow(2, 5), 32)
assertTrue(password.isdigit())
assertRaises(ValueError, log 0)
```
When tests parameters vary in a loop, you can improve error reporting with subsets. Here's an example with the unittest module:
```python
for p, q in generate_parameters():
    with self.subTest(p=p, q=q):
        self.assertEqual()
```
The last core skill is using classes to organize tests:
```python
class SeqTests(TestCase):
    def test_len(self): ...
    def test_indexing(self): ...
    def test_iteration(self): ...
    def test_count(self): ...

class ListTests(SeqTests):
    def test_append(self): ...
    def test_extend(self): ...
    def test_setitem(self): ...
    def test_delitem(self): ...
    def test_insert(self): ...

class ListTests(SeqTests):
    def test_immutability(self): ...
    def test_hashability(self): ...
```

## Shout-outs
If you're going to be in the testing business meet your new best friends:
- **py.test** is vastly superior tool the standard library's **unittest** module. The only advantafe of the latter is that it is part of the standard library.
- **coverage** is essential for knowing what parts of your code haven't been tested. Beware, the urge to increase coverage just for the sake of having a bigger number. Generally, that is a waste of time that could be spent improving code quality in other ways (code review, documentation, user testing, etc.).
 **hypothesis** is especially helpful in getting you to think in terms of specifications, invariants, and contracts. Beware, this tool is also a means and not an end.
- **pyflakes** is one of the least noisy, high-payoff linters. Generally, everything it reports is something you care about.