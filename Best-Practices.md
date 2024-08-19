Documentation
-------------

```python
import math 

def f(u, v):
    l = len(u)
    s = 0
    for i in range(l):
        s += (u[i] - v[i]) ** 2
    return math.sqrt(s)
```

Consider this function `f`.

1. Is it clear for you to understand what the function does?
2. Would you make any changes to the function so that is easier for you to understand its usage?

In software development documentation is very important. Documentation allows ourselves, our collaborators and the future contributors to understand the usage of written code.

There are several ways that we can document source code. The two main ways covered in this workshop are:

- A "manual" for each part of your code
- Meaningful variable and function names 


Adding meaningful variable and function names
--------------------------------------------- 

```python
import math 

def euclidean_distance(u, v):
    vector_length = len(u)
    distance = 0
    for i in range(vector_length):
        distance += (u[i] - v[i]) ** 2
    return math.sqrt(distance)
```

Adding a "manual" for each part of your code
--------------------------------------------- 


```python
import math 

def euclidean_distance(u, v):
    """
    Computes the Euclidean distance between two vectos `u` and `v`.

    The Euclidean distance between `u` and `v`, is defined as:

    sqrt{(u_1 - v_1) ^ 2 + ... + (u_n - v_n) ^ 2}

    Parameters
    ----------
    u : list
        Input vector.
    v : list
        Input vector.

    Returns
    -------
    euclidean : double
        The Euclidean distance between vectors `u` and `v`.
    """
    vector_length = len(u)
    distance = 0
    for i in range(vector_length):
        distance += (u[i] - v[i]) ** 2
    return math.sqrt(distance)
```

Testing
-------

Considering now the function `euclidean_distance` how can we be sure that it is correct?

We know that the euclidean distance of the two vectors

![image](https://github.com/user-attachments/assets/608cf74b-132e-49f9-9b27-6f8e4879b9d6)



```python
u = (2, -1)
v = (-2, 2)

euclidean_distance(u, v)
```

```python
assert euclidean_distance(u, v) == 5
```

