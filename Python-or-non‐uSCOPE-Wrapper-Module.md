## Purpose

MicroSCOPE is primarily a C++ and ROOT framework, but not every useful analysis task is best expressed in C++. The Python wrapper lets an analyser run a Python program through the same configuration-driven module interface used by the rest of MicroSCOPE. This makes it possible to leave code for Python-native data processing, then return to ROOT-based stages without moving that work into an unrelated workflow.

The wrapper deliberately uses a process boundary. It starts a normal Python interpreter as a child process rather than embedding Python in the C++ process. Python and C++ therefore exchange data through files and command-line arguments, not through shared in-memory ROOT objects. A typical analysis can write ROOT files in one stage, process or augment them with PyROOT, uproot, or another Python library, and open the resulting files in a later C++/ROOT stage.

This design keeps Python dependency management separate from the compiled framework while retaining MicroSCOPE's configuration, module lifecycle, logging, and failure handling around the external stage.

## Implementation components

- [`PythonModule`](include/Modules/PythonModule.hxx) implements the MicroSCOPE `Module` interface and owns the configuration-to-command translation.

- [`PythonModule.cxx`](src/Modules/PythonModule.cxx) launches the child process, captures its output, and converts process failures into C++ exceptions.

- [`run_python`](run/run_python.cxx) is the supplied executable entry point. It loads one configuration file, constructs one `PythonModule`, and runs it through `ModuleManager`.

- [`python_example.cfg`](config/python_example.cfg) demonstrates the configuration layout, although its machine-specific paths must be changed before use.

- [`xgboost_training_evaluation.py`](src/Modules/xgboost_training_evaluation.py) is a working analysis use case which receives wrapper-generated command-line options with `argparse`.

## Lifecycle and operation

When `run_python <config.cfg>` is invoked, the following sequence takes place:

1. `run_python` requires exactly one configuration path and loads it into a ROOT `TEnv` object.

2. The `PythonModule` constructor reads and validates the `Python.*` settings, then builds an ordered argument vector.

3. `ModuleManager` calls `PythonModule::Initialise()`.

4. `Initialise()` prints the selected interpreter, script, working directory, and a human-readable representation of the command.

5. The module creates a pipe and forks the MicroSCOPE process.

6. The child redirects both standard output and standard error into the pipe, changes to `Python.WorkingDirectory`, and calls `execvp()` with the argument vector.

7. The parent reads the merged output stream and prints each line with a `[PythonModule]` prefix.

8. The parent waits synchronously for Python to finish. A zero exit status is success; a nonzero exit status or terminating signal becomes an exception and causes `run_python` to return failure.

The Python program runs entirely during `Initialise()`. `PythonModule::Execute()` and `PythonModule::Finalise()` are intentionally empty, and `EntryCount()` returns one so that it satisfies the normal module lifecycle. Consequently, the manager reports a single no-op event-loop iteration after the Python process has completed.

The supplied `run_python` executable registers only the Python module. If a custom runner places it alongside event-processing modules, remember that it is a whole-file or whole-analysis stage rather than an event-by-event stage, and that its one-entry count participates in `ModuleManager`'s entry-count selection.

## Configuration reference

| Key | Requirement and default | Operation |
| --- | --- | --- |
| `Python.Script` | Required with no default. | Names the Python script passed as the first interpreter argument. |
| `Python.PythonExecutable` | Optional, defaulting to `python3`. | Names the executable resolved by `execvp()`. It may be a command found on `PATH` or an explicit virtual-environment interpreter path. |
| `Python.WorkingDirectory` | Optional, defaulting to `.`. | Selects the child process's working directory before the interpreter is executed. |
| `Python.PassConfig` | Optional, defaulting to `false`. | Controls whether the MicroSCOPE configuration path is also passed to the script. |
| `Python.ConfigArg` | Optional, defaulting to `--config`. | Selects the flag placed before the configuration path when `Python.PassConfig` is true. It cannot be empty in that case. |
| `Python.Arguments` | Optional, defaulting to an empty list. | Gives the whitespace-separated, ordered names of arguments to forward. |
| `Python.Arg.<Name>` | Required for every name listed in `Python.Arguments`. | Supplies the whitespace-separated value or values appended after the generated flag. |

Configuration keys outside `Python.Arguments` are not automatically converted to command-line arguments. For example, defining `Python.Arg.ModelOutput` has no effect unless `ModelOutput` also appears in `Python.Arguments`.

### Argument-name conversion

Each name in `Python.Arguments` is converted to a lowercase, kebab-case long option. Common mappings include:

- `InputFiles` becomes `--input-files`.

- `TreeName` becomes `--tree-name`.

- `data_files` becomes `--data-files`.

- `ROOTFile` becomes `--root-file`.

Underscores, hyphens, and dots act as word separators. CamelCase and acronym-to-word transitions also introduce a hyphen.

### Example configuration

The following portable pattern uses explicit paths and passes both the wrapper configuration and several analysis arguments:

```text
Python.Script /path/to/MicroSCOPE/scripts/process_sample.py
Python.PythonExecutable /path/to/venv/bin/python3
Python.WorkingDirectory /path/to/analysis/work
Python.PassConfig true
Python.ConfigArg --microscope-config
Python.Arguments InputFiles OutputFile TreeName RandomParameter
Python.Arg.InputFiles /data/input_a.root /data/input_b.root
Python.Arg.OutputFile /data/output.root
Python.Arg.TreeName nuselection/NeutrinoSelectionFilter
Python.Arg.RandomParameter 0.42

Global.RunLabel python_processing
```

If the wrapper is started with `/path/to/python_stage.cfg`, the effective argument vector is:

```text
/path/to/venv/bin/python3
/path/to/MicroSCOPE/scripts/process_sample.py
--microscope-config
/path/to/python_stage.cfg
--input-files
/data/input_a.root
/data/input_b.root
--output-file
/data/output.root
--tree-name
nuselection/NeutrinoSelectionFilter
--random-parameter
0.42
```

The command printed in the log is a compact, shell-like display of this vector. Execution does not use a shell; every displayed item is passed directly as one argument.

## Writing a compatible Python script

The Python program only needs to accept the generated flags and communicate failure through its exit status. For example:

```python
#!/usr/bin/env python3

import argparse


def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("--microscope-config")
    parser.add_argument("--input-files", nargs="+", required=True)
    parser.add_argument("--output-file", required=True)
    parser.add_argument("--tree-name", required=True)
    parser.add_argument("--random-parameter", type=float, required=True)
    args = parser.parse_args()

    print(f"Processing {len(args.input_files)} files", flush=True)
    # Read the input ROOT files and write args.output_file here.


if __name__ == "__main__":
    main()
```

`argparse` is convenient but not required. Any Python command-line parser can be used as long as its flags match the names generated by the wrapper. Unhandled exceptions naturally produce a nonzero Python exit status and fail the MicroSCOPE run.

## Logging and failure behaviour

- Both Python standard output and standard error are captured and given the same `[PythonModule]` prefix.

- Python output is streamed as complete lines, with a final unterminated line printed when the pipe closes.

- Python may buffer standard output because it is writing to a pipe. Use `print(..., flush=True)`, `PYTHONUNBUFFERED=1`, or another unbuffered Python configuration when immediate progress messages matter.

- A missing required configuration key is reported before the child process starts.

- A failure to change directory or execute the interpreter exits the child with status `127`; the parent reports that as a Python-process failure after printing the underlying error.

- Any other nonzero Python exit code causes `run_python` to exit with status `1` after reporting the original child exit code.

- A child terminated by a signal is reported separately with the signal number.

## Boundaries and practical considerations

- Values in `Python.Arg.<Name>` are split on whitespace. Quoting in the configuration does not preserve a value containing spaces, so paths and individual values should not contain whitespace.

- Shell syntax is not interpreted. Wildcards, environment-variable references, redirections, pipes, and command substitutions are passed literally rather than expanded.

- Relative script paths are resolved after changing to `Python.WorkingDirectory`.

- Relative file arguments are interpreted by the Python program from `Python.WorkingDirectory`.

- A relative configuration path forwarded by `Python.PassConfig` is also interpreted from `Python.WorkingDirectory`. Passing an absolute configuration path to `run_python` avoids this surprise.

- The child inherits the parent environment, including `PATH`, `PYTHONPATH`, ROOT setup, and any active uboonecode environment.

- All forwarded values begin as strings. Type conversion, cardinality checks, file validation, and analysis-specific defaults belong in the Python argument parser.

- Execution is synchronous. MicroSCOPE waits for the Python stage to finish and does not run it in the background.

- There is no in-memory interchange between Python and C++. ROOT files or other explicit artifacts are the stable hand-off point when moving between Python and pure ROOT stages.