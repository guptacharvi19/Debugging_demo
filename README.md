# Debugging with `pdb`

## Overview

Python's built-in **pdb** (Python Debugger) is an interactive debugging tool that helps inspect program execution, identify errors, and understand code behavior. It allows developers to pause execution, examine variables, step through code line by line, and evaluate expressions.

## Starting the Debugger

Run a script with `pdb`:

```bash
python -m pdb your_script.py
```

Or insert a breakpoint directly in the code (Python 3.7+):

```python
breakpoint()
```

Alternatively:

```python
import pdb

pdb.set_trace()
```

Execution will pause at the breakpoint and enter the interactive debugger.

## Common `pdb` Commands

| Command        | Description                                                  |
| -------------- | ------------------------------------------------------------ |
| `n` (next)     | Execute the current line and move to the next line.          |
| `s` (step)     | Step into a function call.                                   |
| `c` (continue) | Continue execution until the next breakpoint or program end. |
| `l` (list)     | Display the source code around the current line.             |
| `p variable`   | Print the value of a variable or expression.                 |
| `pp variable`  | Pretty-print a variable.                                     |
| `w` (where)    | Display the current call stack.                              |
| `q` (quit)     | Exit the debugger and terminate the program.                 |

## Example

```python
def divide(a, b):
    breakpoint()
    return a / b

result = divide(10, 2)
print(result)
```

When execution reaches `breakpoint()`, the debugger opens, allowing inspection of variables and step-by-step execution.

## Benefits

* Identifies bugs by tracing program execution.
* Enables inspection of variable values at runtime.
* Supports step-by-step execution for easier debugging.
* Helps understand program flow and diagnose logical errors efficiently.
