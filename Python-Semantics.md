We all need to use the same coding style so that our entire solution looks neat and professional.

Also, I think an object-oriented approach is good so that we can all have separate object files that we work on independently.

This is the guide to [PEP 8](https://www.python.org/dev/peps/pep-0008/) that we will use to style our code.

in general it looks like:
```
"""
example_file.py
Author: Firstname Lastname
Purpose: explains the objective of this file.
"""

# comment explains what this class does
def class my_class:
    def __init__(self):
        self.my_int = 0
    
    # comment explains this function and its parameters
    def long_func_name(self, param1, param2):
        return 0        
```