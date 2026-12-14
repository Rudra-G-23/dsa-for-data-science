# Python fundamentals for DSA and machine learning

Open `00_START_HERE.ipynb` for the course index. There are 19 lesson notebooks, 19 corresponding practice notebooks, 112 runnable example sections and 124 original exercises. Practice is intentionally unsolved, with starter code and output checks.

## Run locally

From the repository root, create the Python 3.13 environment and install the notebook kernel:

```bash
uv sync
```

Open the repository root in VS Code. In a notebook, choose **Select Kernel > Python Environments > .venv (Python 3.13)**. If VS Code remembers an older interpreter, use **Python: Select Interpreter** and select `.venv/bin/python`, then select the notebook kernel again.

The project uses Python 3.13. Built-in `frozendict` requires Python 3.15 and is guarded in the notebooks. Keep the `lessons/` and `practice/` folders together for relative links. No code relies on the output from another notebook.

## Contents

| # | Lesson | Practice | Priority |
|---|---|---|---|
| 01 | [Variables and basic data types](lessons/01_types_and_variables.ipynb) | [Practice (6 questions)](practice/01_types_and_variables_practice.ipynb) | Core |
| 02 | [Operators and membership](lessons/02_operators.ipynb) | [Practice (7 questions)](practice/02_operators_practice.ipynb) | Core |
| 03 | [Lists](lessons/03_lists.ipynb) | [Practice (7 questions)](practice/03_lists_practice.ipynb) | Core |
| 04 | [Tuples](lessons/04_tuples.ipynb) | [Practice (6 questions)](practice/04_tuples_practice.ipynb) | Core |
| 05 | [Strings](lessons/05_strings.ipynb) | [Practice (7 questions)](practice/05_strings_practice.ipynb) | Core |
| 06 | [Dictionaries](lessons/06_dictionaries.ipynb) | [Practice (7 questions)](practice/06_dictionaries_practice.ipynb) | Core |
| 07 | [Sets](lessons/07_sets.ipynb) | [Practice (7 questions)](practice/07_sets_practice.ipynb) | Core |
| 08 | [Frozen sets](lessons/08_frozensets.ipynb) | [Practice (6 questions)](practice/08_frozensets_practice.ipynb) | Core |
| 09 | [Frozen dictionaries and read-only mappings](lessons/09_frozen_dictionaries.ipynb) | [Practice (8 questions)](practice/09_frozen_dictionaries_practice.ipynb) | Core |
| 10 | [Container comparison: ordering, duplicates, mutability and copying](lessons/10_container_comparison.ipynb) | [Practice (7 questions)](practice/10_container_comparison_practice.ipynb) | Core |
| 11 | [Conditionals: if, elif, else](lessons/11_conditionals.ipynb) | [Practice (6 questions)](practice/11_conditionals_practice.ipynb) | Core |
| 12 | [For loops and range](lessons/12_for_and_range.ipynb) | [Practice (7 questions)](practice/12_for_and_range_practice.ipynb) | Core |
| 13 | [While loops](lessons/13_while_loops.ipynb) | [Practice (6 questions)](practice/13_while_loops_practice.ipynb) | Core |
| 14 | [Loop control and nested loops](lessons/14_loop_control_and_nested.ipynb) | [Practice (6 questions)](practice/14_loop_control_and_nested_practice.ipynb) | Core |
| 15 | [Comprehensions and generators](lessons/15_comprehensions.ipynb) | [Practice (7 questions)](practice/15_comprehensions_practice.ipynb) | Core |
| 16 | [Functions and arguments](lessons/16_functions.ipynb) | [Practice (6 questions)](practice/16_functions_practice.ipynb) | Core |
| 17 | [Standard-library collections](lessons/17_standard_collections.ipynb) | [Practice (6 questions)](practice/17_standard_collections_practice.ipynb) | Optional |
| 18 | [Bytes and bytearray](lessons/18_bytes_and_bytearray.ipynb) | [Practice (6 questions)](practice/18_bytes_and_bytearray_practice.ipynb) | Optional |
| 19 | [Typed arrays versus Python lists](lessons/19_arrays.ipynb) | [Practice (6 questions)](practice/19_arrays_practice.ipynb) | Optional |

## Verification

Lesson cells and untouched exercise cells are executed using the available Python runtime. Native Python 3.15-only code is guarded on older interpreters.
