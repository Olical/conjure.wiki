> [Python](https://www.python.org/) is a programming language that lets you work more quickly and integrate your systems more effectively.

Conjure starts a Python REPL within Neovim when you first open a Python file. The client requires tree sitter support to operate, so make sure you've set up tree sitter and run `:TSInstall python` first.

We set `__name__` to `__repl__` which means you can alter your program entry point to include `__repl__` if you wish to execute your software from the REPL as well as the command line.

```python
if __name__ == "__main__" or "__repl__":
```

You should be able to evaluate files and forms as you would with other Conjure supported languages.

## Prerequisites

1. Install the latest [Neovim](https://neovim.io/).
1. Install the [Conjure](https://github.com/Olical/conjure#installation) plugin.
1. Install [Python](https://www.python.org/).
1. Ensure that you have tree sitter set up and the Python support installed.

## Open and edit!

You should now be able to open any `.py` file and evaluate as you would normally.

If you're unsure how to evaluate things with Conjure, please refer to `:help conjure`, `:help conjure-client-python-stdio` and `:ConjureSchool` (an interactive tutorial).