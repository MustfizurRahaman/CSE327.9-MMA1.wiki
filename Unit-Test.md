# Python Unit Test Module
[unittest — Unit testing framework](https://docs.python.org/3/library/unittest.html#module-unittest)


# Overview

The unittest unit testing framework was originally inspired by JUnit and has a similar flavor as major unit testing frameworks in other languages. It supports test automation, sharing of setup and shutdown code for tests, aggregation of tests into collections, and independence of the tests from the reporting framework.

To achieve this, unittest supports some important concepts in an object-oriented way:

### Test fixture

A test fixture represents the preparation needed to perform one or more tests, and any associated cleanup actions. This may involve, for example, creating temporary or proxy databases, directories, or starting a server process.

### Test case

A test case is the individual unit of testing. It checks for a specific response to a particular set of inputs. unittest provides a base class, TestCase, which may be used to create new test cases.

### Test suite

A test suite is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.

### Test runner

A test runner is a component which orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.

### Basic Example

The unittest module provides a rich set of tools for constructing and running tests. This section demonstrates that a small subset of the tools suffices to meet the needs of most users.

Here is a short script to test three-string methods:

```
import unittest

class TestStringMethods(unittest.TestCase):

    def setUp(self):

        self.text = "Hello"


    def tearDown(self):
        
        pass


    def test_upper(self):

        self.assertEqual(self.text.upper(), 'HELLO')


    def test_isupper(self):

        self.assertTrue('HELLO'.isupper())
        self.assertFalse('Hello'.isupper())


    def test_split(self):

        s = 'hello world'
        self.assertEqual(s.split(), ['hello', 'world'])

        # check that s.split fails when the separator is not a string
        with self.assertRaises(TypeError):
            s.split(2)


if __name__ == '__main__':
    unittest.main()
```



# Usage

* Import unittest
* Test name must start with test_
* From terminal run command: python file_name.py

## Testing these methods:

```
def add(x, y):

    return x + y


def subtract(x, y):

    return x - y


def multiply(x, y):

    return x * y


def divide(x, y):

    if y == 0:
      
        raise ValueError('Can not divide by zero!')

    return x / y

```

## Test Class


```
import unittest
import calc


class TestCalc(unittest.TestCase):


    def test_add(self):
   
        self.assertEqual(calc.add(10, 5), 15)
        self.assertEqual(calc.add(-1, 1), 0)
        self.assertEqual(calc.add(-1, -1), -2)


    def test_subtract(self):
   
        self.assertEqual(calc.subtract(10, 5), 5)
        self.assertEqual(calc.subtract(-1, 1), -2)
        self.assertEqual(calc.subtract(-1, -1), 0)


    def test_multiply(self):

        self.assertEqual(calc.multiply(10, 5), 50)
        self.assertEqual(calc.multiply(-1, 1), -1)
        self.assertEqual(calc.multiply(-1, -1), 1)


    def test_divide(self):

        self.assertEqual(calc.divide(10, 5), 2)
        self.assertEqual(calc.divide(-1, 1), -1)
        self.assertEqual(calc.divide(-1, -1), 1)
        self.assertEqual(calc.divide(5, 2), 2.5)

        with self.assertRaises(ValueError):
            calc.divide(10,0)


if __name__ == '__main__':
    unittest.main()
```