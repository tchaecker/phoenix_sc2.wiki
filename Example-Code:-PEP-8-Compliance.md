## Introduction

This page provides examples of Python code snippets that adhere to PEP 8 guidelines, illustrating best practices in action.
## Code examples for each rule
1. **Indentation:**
   ```python
   def function():
       # 4 spaces indentation
       for i in range(10):
           print(i)
   ```

2. **Line Length and Continuation:**
   ```python
   # Lines no longer than 79 characters
   a_long_variable_name = function_name(parameter_one, parameter_two,
                                        parameter_three, parameter_four)
   ```

3. **Blank Lines:**
   ```python
   # Two blank lines between top-level functions
   def first_function():
       pass


   def second_function():
       pass
   ```

4. **Imports:**
   ```python
   # Grouped imports
   import os
   import sys

   from third_party import lib1, lib2
   from local_module import local_class
   ```

5. **Whitespace:**
   ```python
   # Correct spacing around operators and after commas
   my_list = [1, 2, 3, 4]
   x = x + 1
   ```

6. **Comments:**
   ```python
   # Inline comment with two spaces before and a space after the #
   total = total + 1  # Increment total
   ```

7. **Naming Conventions:**
   ```python
   # Class names using CamelCase
   class MyClass:
       pass

   # Functions and variables in lowercase with underscores
   def my_function():
       my_variable = 0
       return my_variable
   ```

These examples illustrate basic adherence to PEP 8 standards. For a full understanding, review the [PEP 8 document](https://www.python.org/dev/peps/pep-0008/).

## Self-reference

This page provides a quick reference for developers to check and write code that complies with PEP 8, enhancing readability and maintainability of the Phoenix SC2 project.