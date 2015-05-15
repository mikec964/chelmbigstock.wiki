Our code is packaged like this:
```
    __init__.py
    program1.py
    /data
    /chelmbigstock
        __init__.py
        chelmbigstock.py
        Stock.py
    /tests
        __init__.py
        stock_tests.py
```

The challenge is to enable the code in stock_tests.py to be able to call modules in chelmbigstock.py and Stock.py.

Note: You have to put the `__init__.py` file into the directories so that Python will consider them modules and you can call them from the tests folder.

Note #2: Test names must be separated by an underscore, not a dash. [Really](http://stackoverflow.com/questions/5088960/python-unittest-discovery-does-not-discover-tests?rq=1).

## Solution 1
In the code do this:

```python
import unittest
from ..chelmbigstock.stock import Stock
```

To run these tests, cd to the PARENT of chelmbigstock, then:

    $ python -m chelmbigstock.tests.stocktests


## Solution 2
This is my preferred solution. In the code do this:

```python
import os
import sys
sys.path.append(os.path.abspath('..'))
from poiguardians.base import *
import unittest
```

You can run this test by executing it directly:

    $ python -m unittest mytest  # leave off the .py extension

You can run all tests in this directory with:

    $ python -m unittest discover -p '*tests.py'

**Note:** If you name the test files test_something.py and test_somethingelse.py, then you can find and run them all with just:

    python -m unittest discover

I prefer to name the tests using the form something_tests.py and somethingelse_tests.py so it is easier to read the list in the directory.

I've created some aliases in .bashrc:

    alias pytest='python -m unittest'
    alias pytests='python -m unittest discover -p "*tests.py"'

# Sample test
```python
#!/usr/bin/env python3

import unittest

import os
import sys
sys.path.append(os.path.abspath('..'))

from match import *


class testMatch(unittest.TestCase):
    def test_nothing0(self):
        self.assertEqual(1, 1)

    def test_nothing1(self):
        self.assertTrue(1)

    def test_nothing2(self):
        pass


if __name__ == '__main__':
    unittest.main()
```

