# EasyMachineLanguage

**English** | [日本語](README.ja.md)

## Overview

A standalone C++17 library that parses, validates and runs line-oriented programs with FOR/IF control syntax.
The host application defines the meaning of commands, and of the identifiers used in conditions, through `ProgramHost`.

## Features

- `FOR` loops over integer ranges with an optional step, and `IF`/`ELSE` branches
- Loop variables expanded into command lines, and errors that report the source position
- Validation before execution, with the host's validation state merged across IF branches
- Command lines passed to the host unchanged, so your own DSL can express multi-axis moves and path commands

## Requirements

- CMake 3.16 or later
- A C++17 compiler

## Build and test

```sh
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

## Quick start

Programs use the line-oriented syntax below. The host's `ProgramHost` implementation validates and runs the actual
commands.

```text
FOR step = 1 TO 3
MOVE X{step}
END

FOR position = 100 TO 300 STEP 50
MOVE X{position}
END

IF position <= 10
STOP
ELSE
MOVE X20
END
```

See the usage guide for the full syntax and how to embed the library.

## Documentation

- [Usage guide (Japanese)](docs/USAGE.md): syntax, limits, build, tests, installation
- [Development guide (Japanese)](docs/DEVELOPMENT.md): extending `ProgramHost`, the validation/execution model, tests

## License and disclaimer

Released under the [MIT License](LICENSE). You are free to copy, modify, redistribute and use it commercially.

This software is provided "AS IS", without warranty of any kind, including any warranty of operation, safety or
fitness for a particular purpose. **You use it entirely at your own risk.**
The author is not liable for any damage arising from the use of, or inability to use, this software.
