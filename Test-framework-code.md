The best explanation I've found for this is on [StackOverFlow](http://stackoverflow.com/questions/1896918/running-unittest-with-typical-test-directory-structure). It's flippin' genius. 

Our code is packaged like this:
```
/league
    __init__.py  # makes league a package
    program1.py
    /data
    /code
        __init__.py       # makes code a package
        chelmbigstock.py  # this is a module
        Stock.py          # this is a module
    /test
        __init__.py  # makes test a package
        test_stock.py
```

The challenge is to enable the code in test_stock.py to be able to call modules in chelmbigstock.py and Stock.py.

Step 1: You have to put the `__init__.py` file into the directories so that Python will consider them modules and you can import them from the test_stock.py program.

Note #2: Test names must be separated by an underscore, not a dash. [Really](http://stackoverflow.com/questions/5088960/python-unittest-discovery-does-not-discover-tests?rq=1).

## Preferred Solution
file: test_stock.py
```python
#!/usr/bin/env python3

import unittest

import os
import sys
sys.path.append(os.path.abspath('..'))

from Stock import *


class testMatch(unittest.TestCase):
    def test_loadsfile(self):
        self.assertEqual(loadfile, 1)


if __name__ == '__main__':
    unittest.main()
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
http://stackoverflow.com/questions/1270951/python-how-to-refer-to-relative-paths-of-resources-when-working-with-code-repo

```python
#!/usr/bin/env python3

import os
import sys
import csv


def read_players():
    # read ./data/players.csv
    datadir = 'data'
    filename = 'players.csv'
    # Use dirname(__file__) so this runs even when called from ./tests
    filepath = os.path.join(os.path.dirname(__file__), datadir, filename)
    players = []

    with open(filepath, newline='') as csvfile:
            player_reader = csv.reader(csvfile, delimiter=' ')
            for row in player_reader:
                players.append(row)
    return players


def match_players():
    # create combinations
    pass


def print_matches():
    pass


if __name__ == "__main__":
    read_players()
    match_players()
    print_matches()
```
