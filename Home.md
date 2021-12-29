Introduction

Scrapes a [website](https://wordfind.com/hangman-solver/) to find the possible solutions to a fill in the blanks/hangman question.

```python
import hangman
```

The hangman package contains one class, which is HangmanSolver. HangmanSolver has an optional argument which is interactive, interactive uses print statements and inputs to receive input from the user. Interactive defaults to False.

```python
import asyncio
from hangman import HangmanSolver as h
Solve = asyncio.run(h.solve('Cak_'))
```
Solve is a `<class 'hangman.main.HangmanSolver.Words'>`, which has the attributes -

.len = The number of solves generated.
.words = The actual solves, in a list.
.query = The query string, in this case, it's `Cak_`.

```
Solve.len
> 4

Solve.words
> ['Cake', 'Cake', 'Caky', 'Caky']

Solve.query
> 'Cak_'
```

At any time, you can view in the attributes of not only this object, but of any python object by doing `dir(object)`.
```python
dir(Solve)
> ['__annotations__', '__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__le__', '__lt__', '__module__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__str__', '__subclasshook__', '__weakref__', 'len', 'query', 'words']
```

All functions and classes in the package have docstrings, which you can access by doing `.__doc__`.

```python
Solve.__doc__
> 'The words class, which contains the result of the Solver.\n        len:int = the number of possible answers.\n        words:list = the list of possible answers.\n        query:str = the query used to get the words.\n        '
```

Docstrings for object attributes are not supported (not planning on adding them either) and will result in either a string, or an integer docstring instead.

There's not much to this package, hence the short documentation, it's 60 lines long, and black formatted if that matters.

TheOnlyWayUp#1231 - https://github.com/TheOnlyWayUp