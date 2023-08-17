# Application of Knowledge
Let's apply the tools learned to improve some test code.

## Sample Test Data
Here is some data we've collected and some test parameters:
```python
import re
device_status = 'Status: connected'
load_limits = False
load = 75
dead_ports = {12, 8, 15, 25}
ports_in_use = {18, 14, 6, 7, 20}
allowed_ports = {2, 3, 4, , 5, 6, 7, 8, 9, 10, 12, 14, 16, 18, 20, 22}

def is_active(x):
    """Predictate returning True if x is even."""
    return x % 2 == 0
```

## Challenge: Improve the Tests
Categorize load level
```python
if load >= 70:
    category == 'heavy'
else:
    category == 'light'
```
```python
# ternary operator // conditional expression
category = 'heavy' if load >= 70 else 'light'
```
Load over 50 when limits are off
```python
if load_limits == True:
    assert True
elif load > 50:
    assert True
else:
    assert False
```
```python
assert load_limits or load >= 50    # short-circuit or
```

Verify load is a percentage
```python
assert isinstance(load, int)
assert load >= 0
assert load <= 100
```
```python
assert isinstance(load, int) and 0 <= load <= 100    # short-circuit and
```

Load above 50 and rounded to nearest five
```python
assert (load == 50 or load == 65 or load == 75 or load == 85 or load == 95)
```
```python
assert load in {55, 65,75, 85, 95}    # set
```

Verify connection
```python
assert 'connected' in device_status
```
```python
# split tested whole words, it compares a set
assert 'connected' in device_status.split()
```

Verify connection(case-insensitive)
```python
assert 'Status' in device_status or 'status' in device_status
assert 'Connected' in device_status or 'connected' in device_status
```
```python
assert re.search(r'[Ss]tatus: [Cc]onnected', device_status)    # regular expr
```

Test Objective: Make sure none of the ports in use are dead ports
```python
overlap = False
for port in ports_in_use:
    if port in dead_ports:
        overlap = True
assert not overlap
```
```python
assert not any([port in dead_ports for port in ports_in_use])    # list comprehension
assert not any(port in dead_ports for port in ports_in_use)      # genexpr
assert not dead_ports.intersection(ports_in_use)                 # set not in both sets
assert dead_ports.isdisjoint(ports_in_use)                       # set non-overlapping
```

Test Objective: Make sure at least one of the ports in use is active
```python
num_ports_in_use = 0
for port in ports_in_use:
    if is_active[port]:
        num_ports_in_use = num_ports_in_use + 1
assert num_ports_in_use >= 1
```
```python
assert sum([is_active(port) for port in ports_in_use]) >= 1    # list comprehension
assert sum(is_active(port) for port in ports_in_use) >= 1      # genexpr
assert any(is_active(port) for port in ports_in_use)           # reduce to any
assert any(map(is_active, ports_in_use))                       # map
```

Test Objective: Make sure that all the ports in use are under 1024
```python
okay = True
for port in ports_in_use:
    if port >= 1024:
        okay = False
assert okay
```
```python
assert sum([port < 1024 for port in ports_in_use]) == len(ports_in_use)    # list comprehension
assert all([port < 1024 for port in ports_in_use])                         # all are true
assert all(map(lambda port: port < 1024, ports_in_use))                    # map lambda function
assert all(port < 1024 for port in ports_in_use)                           # genexpr

```

Test Objective: Make sure that all the ports in use are allowed ports
```python
for port in ports_in_use:
    if port in allowd_ports:
        assert True
    else:
        assert False
```
```python
assert all(port in allowd_ports for port in ports_in_use)    # genexpr
assert ports_in_use <= allowed_ports                         # set subset
```
