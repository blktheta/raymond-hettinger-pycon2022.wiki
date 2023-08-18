# Writing Great Documentation
A useful place to start is with thinking about the target audience of docstrings. One obvious reader is consumers of your modules, classes and functions.

By [PEP 257 – Docstring Conventions](https://peps.python.org/pep-0257/), docstrings are in the following locations:
- At the module level describing the module at a high level
- At the function level describing the purpose of the function, arguments, return values and so on
- At the class level describing the purpose of the class, it’s functions, attributes etc.

## PEP 257 Conventions
For consistency, always use `"""triple double quotes"""` around docstrings. Use `r"""raw triple double quotes"""` if you use any backslashes in your docstrings. For Unicode docstrings, use `u"""Unicode triple-quoted strings"""`.

There are two forms of docstrings: one-liners and multi-line docstrings.

### One-line Docstrings
One-liners are for really obvious cases. They should really fit on one line. For example:
```python
def kos_root():
    """Return the pathname of the KOS root directory."""
    global _kos_root
    if _kos_root: return _kos_root
    ...
```
Notes:
- Triple quotes are used even though the string fits on one line. This makes it easy to later expand it.
-The closing quotes are on the same line as the opening quotes. This looks better for one-liners.
- There’s no blank line either before or after the docstring.
- The docstring is a phrase ending in a period. It prescribes the function or method’s effect as a command (“Do this”, “Return that”), not as a description; e.g. don’t write “Returns the pathname …”.
- The one-line docstring should NOT be a “signature” reiterating the function/method parameters (which can be obtained by introspection). Don’t do:
```python
def function(a, b):
    """function(a, b) -> list"""
```

This type of docstring is only appropriate for C functions (such as built-ins), where introspection is not possible. However, the nature of the return value cannot be determined by introspection, so it should be mentioned. The preferred form for such a docstring would be something like:
```python
def function(a, b):
    """Do X and return a list."""
```
(Of course “Do X” should be replaced by a useful description!)

### Multi-line Docstrings
Multi-line docstrings consist of a summary line just like a one-line docstring, followed by a blank line, followed by a more elaborate description. The summary line may be used by automatic indexing tools; it is important that it fits on one line and is separated from the rest of the docstring by a blank line. The summary line may be on the same line as the opening quotes or on the next line. The entire docstring is indented the same as the quotes at its first line (see example below).
```python
def complex(real=0.0, imag=0.0):
    """Form a complex number.

    Keyword arguments:
    real -- the real part (default 0.0)
    imag -- the imaginary part (default 0.0)
    """
    if imag == 0.0 and real == 0.0:
        return complex_zero
    ...

```

## Docstrings
The most important modules, functions and classes to include docstrings for are those that are used by others. To help us understand what we should put in each of the module, function and class docstrings, we will discuss the purpose of these docstrings and provide examples for writing them.

### Module Docstrings
From PEP 257:
> The docstring for a module should generally list the classes, exceptions and functions (and any other objects) that are exported by the module, with a one-line summary of each. (These summaries generally give less detail than the summary line in the object’s docstring.) The docstring for a package (i.e., the docstring of the package’s __init__.py module) should also list the modules and subpackages exported by the package.

Here is an example module docstring which includes a short description of the module and for all the public functions and classes:
```python
"""Class docstring arguments section checks.
 
Functions:
    check: Check a class docstring attributes section.
    is_property_decorator: Checks whether a decorator implies a method is a property.
 
Classes:
    VisitorWithinClass: visit AST nodes of a class to gather all of it's attributes.
"""
```

### Function Docstrings
From PEP 257:
> The docstring for a function or method should summarize its behavior and document its arguments, return value(s), side effects, exceptions raised, and restrictions on when it can be called (all if applicable). Optional arguments should be indicated. It should be documented whether keyword arguments are part of the interface.

Here is an example of a function docstring for the `check()` function which includes a short and long description and a description of the arguments and yield value:
```python
"""Check that all class attributes are described in the docstring.
 
Check the class has at most one attrs section.
Check that all attributes of the class are documented.
Check that no attributes the class doesn't have are documented.
Check that a class without attributes does not have an attrs section.
 
Args:
    docstr_info: Information about the sections of the docstring, such as the attributes
        described in the attributes section.
    docstr_node: The AST node of the docstring, used to target messages related to the
        docstring.
    class_assign_nodes: The attributes of the class assigned at the class level.
    method_assign_nodes: The attributes of the class assigned in it's methods.
 
Yields:
    All the problems with the attributes section of the docstring.
"""
```

### Class Docstrings
From PEP 257:
> The docstring for a class should summarize its behavior and list the public methods and instance variables. If the class is intended to be subclassed, and has an additional interface for subclasses, this interface should be listed separately (in the docstring). The class constructor should be documented in the docstring for its __init__ method. Individual methods should be documented by their own docstring.

> If a class subclasses another class and its behavior is mostly inherited from that class, its docstring should mention this and summarize the differences. Use the verb “override” to indicate that a subclass method replaces a superclass method and does not call the superclass method; use the verb “extend” to indicate that a subclass method calls the superclass method (in addition to its own behavior).

Here is an example class docstring which includes a short description of the class, attributes and functions of the `VisitorWithinClass` class:
```python
"""Visits AST nodes within a class but not nested class and functions nested within functions.
 
Attrs:
    class_assign_nodes: All the assign nodes and properties encountered within the class.
    method_assign_nodes: All the assign nodes encountered within the class methods.
 
Functions:
    visit_assign: triggered for each assign node which records the node on the instance.
    visit_any_function: triggered for each function node.
    visit_once: ensures that the visit functionality for a node is only executed once.
    visit_top_level: ensures that the visit functionality for a node is not executed for nested
        nodes.
"""
```

## Test Docstrings
Writing great test documentation as you are writing tests will improve your tests and help you and others reading the tests later. Writing test documentation before you write test code is a similar concept and comes with similar benefits as TDD. In particular, before you can write a test, you need to know what you are actually going to test. Expressing that in words will help you figure out what you need to write in code.

A good way to frame a test is to think about what you need before the test can be executed (*the test setup*), what you are going to do during the test (*the execution*) and what you need to check to ensure the test succeeded (*the checks*).

In our example of an API to create a new user we will start with what you need before you can run the test (the test setup which may involve fixtures). This should be things like defining test data such as constants, setting up a database connection, creating an instance of a class you are about to test or anything else that you need to be able to run the function or piece of code under test.
Notes:
- We will need a running instance of our API
- We need to connect the API to a database (which may be mocked or could be an in-memory database)
- The database needs to have a few tables defined, such as the user table
- We will need some test data for the user to be created, such as a name, email address and password

The next section is the test execution. This can be as simple as just calling a function with the data created during the setup or may involve running a few functions, retrieving class attributes and or sending a HTTP request. For the documentation, describe what the code being tested should do, such as, calling an API endpoint with the test data created during setup. In the case of creating a new user for our website, it would be sending a POST to the /user endpoint with the name, email address and password we defined during the test setup.

The last part of a test is where you check that the execution went as you expected. It is also good to limit the complexity here although sometimes a few closely related checks can be performed in the same test. For the documentation, describe the final state you expect the system to be in. In the case of creating a new user for our website, we should probably check that the response was a 2XX series response and that the user data was added to the database. In this case we have two checks in the same test because they are closely related.

The final test documentation for creating a user might look like the following:
```python
def test_create_user():
    """
    given a running API instance connected to an
        in-memory database with the user table
        created and the name, email and password
        for a user
    when the user name, email and password is
        sent to the /user endpoint as a POST
    then a 2XX response is returned and the user
        data is added to the user table.
    """
```
You can see that, writing down the test setup, execution and checks helped us figure out exactly what we need to do in the code of the test. Having established that all the expected behaviours should have an associated test, tests are essentially documenting the requirements of the project.

For example, consider the following code that implements the test case we documented above and see if it is clear from the code alone what the test is expecting of the API:
```python
def test_create_user(db):
    user = {
        "name": "David",
        "email": "david@jdkandersson.com",
        "password": "secure",
    }
 
    requests.post("localhost/user", data=user)
 
    users = db.user.select()
    assert len(users) == 1
    assert users[0].name == user["name"]
    assert users[0].email == user["email"]
    assert users[0].password == hashed(user["password"])
```
You can guess what is going on although you won’t know that the user table needs to have been created. The test implies that the API needs to be running and connected to the database although it isn’t clear whether the database is mocked or we’re actually connecting to the production database. Additionally, the HTTP response code isn’t being checked, it is up to the reader to guess whether the response code check was intended to be included or is deliberately left out.

Full code example:
```python
def test_create_user(db):
    """
    given a running API instance connected to an
        in-memory database with the user table
        created and the name, email and password
        for a user
    when the user name, email and password is
        sent to the /user endpoint as a POST
    then a 2XX response is returned and the user
        data is added to the user table.
    """
    user = {
        "name": "David",
        "email": "david@jdkandersson.com",
        "password": "secure",
    }
 
    requests.post("localhost/user", data=user)
 
    users = db.user.select()
    assert len(users) == 1
    assert users[0].name == user["name"]
    assert users[0].email == user["email"]
    assert users[0].password == hashed(user["password"])
```