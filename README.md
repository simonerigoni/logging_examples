# Logging examples

[![CI](https://github.com/simonerigoni/logging_examples/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/simonerigoni/logging_examples/actions/workflows/ci.yml?query=branch%3Amain) [![License](https://img.shields.io/github/license/simonerigoni/logging_examples)](LICENSE.md) [![Python](https://img.shields.io/badge/python-3.15-blue)](pyproject.toml) [![uv](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/uv/main/assets/badge/v0.json)](https://github.com/astral-sh/uv) [![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit)](https://github.com/pre-commit/pre-commit) [![Renovate](https://img.shields.io/badge/renovate-enabled-brightgreen?logo=renovatebot)](https://renovatebot.com)

## Introduction

Logging means to track what events happens when you run some software. In Python the easiest way to do that is to use print() statements when your code needs to perform actions that you want to track. If you need some more advanced logging (i.e. save the logs in a file or in a database table) the easiest way is to use [logging](https://docs.python.org/3/library/logging.html).

Another point to consider is: when do you have to use logging vs raise an exception? In a nutshell as always it depends on what you have to do. How the software is expected to behave? Is the error so critical that further steps cannot/should not be done? In this case the exception is the expected behaviour. Is it ok to go on with the execution of the code even if we got some errors? Ok in this case let's keep track that we got some errors but let's continue if the execution of the code. Really interesting discussion on reddit about this [topic](https://www.reddit.com/r/learnpython/comments/9l0aqb/when_should_i_use_loggererror_vs_raise_exception/).

Setup for this examples: let's generates random integers and let's suppose that the values generated must respect some thresholds which indicates if a value is a warning, an error or a critical error. We will use the logging levels:

| Level    | When it’s used                                                                                                                                |
|----------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| DEBUG    | Detailed information, typically of interest only when diagnosing problems                                                                     |
| INFO     | Confirmation that things are working as expected                                                                                              |
| WARNING  | An indication that something unexpected happened, or indicative of some problem in the near future. The software is still working as expected |
| ERROR    | Due to a more serious problem, the software has not been able to perform some function                                                        |
| CRITICAL | A serious error, indicating that the program itself may be unable to continue running                                                         |

## Software and Libraries

This project uses Python 3.15 and the most important packages are:

- [logging](https://docs.python.org/3/library/logging.html)
- [sqlite3](https://docs.python.org/3/library/sqlite3.html)

## Local configuration

To set up a local environment and install all dependencies, run `uv sync` from the project folder.

Then run the checks with:

```bash
uv run pre-commit run --all-files
uv run pytest
```

The PowerShell helpers in `my_scripts/` are leftover legacy wrappers (pip, autopep8, pycodestyle) and are kept only because they are not simple uv/ruff/pytest wrappers.

## Code Quality

Code quality is maintained through automated checks and linting using pre-commit.

Pre-commit is a framework for managing and maintaining multi-language pre-commit hooks. A pre-commit hook is a script that runs before a commit operation in a version control system. This allows to shift left code quality checks and remediations. You can change the hooks by updating the file `.pre-commit-config.yaml`.

To trigger the pre-commit hooks without an actual commit you can run `pre-commit run --all-files -v`.

It is also possible to run manually the individual tools:

- `uv run ruff check --fix`
- `uv run ruff format .`
- `uv run pyright .`

The PowerShell helpers in `my_scripts/` still invoke autopep8 and pycodestyle as leftover legacy wrappers; prefer ruff.

## Testing

Tests are implemented using `pytest` and coverage is tracked with `pytest-cov`. See [tests/TESTS.md](tests/TESTS.md) for how to run them and what each test file covers; the coverage report is in [tests/COVERAGE.md](tests/COVERAGE.md).

Alternatively you can still run `.\my_scripts\Test.ps1`.

## Running the code

There are 3 examples:

* example_1: let's use print() to log what is happening in the code.
* example_2: using example_1 as base let's use logging module and create a log file.
* example_3: using the example_2 as base let's track different errors level in different ways. In this example I have also created SQLiteHandler.py to log error messages on a SQL table.

From each example folder you can run `python example_1.py`, `python example_2.py` or `python example_3.py`

The module SQLiteHandler.py can be also run with `python SQLiteHandler.py` to test if everything is working as expected.

## List of activities

In the [TODO.md](TODO.md) file you can find the list of tasks and ongoing activities.

## Licensing and Acknowledgements

Have a look at [LICENSE.md](LICENSE.md) and many thanks to Yarin Kessler for [file_sqlite_handler.py](https://gist.github.com/ykessler/2662203#file_sqlite_handler.py). Also thanks to Corey Schafer for this fantastic video [Python Tutorial: Logging Advanced - Loggers, Handlers, and Formatters](https://www.youtube.com/watch?v=jxmzY9soFXg&t=42s).

## Outro

I hope this repository was interesting and thank you for taking the time to check it out. On my website you can find an [article](https://www.simonerigoni.net/) about it, on Medium a [story](https://medium.com/@simone-rigoni01/logging-with-logging-in-python-d3d8eb9a155a) and on my Blogspot you can find the same [post](https://simonerigoni01.blogspot.com/) in Italian. Let me know if you have any question and if you like the content that I create feel free to [buy me a coffee](https://www.buymeacoffee.com/simonerigoni).
