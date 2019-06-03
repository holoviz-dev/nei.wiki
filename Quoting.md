## Goals

NEI always tries to satisfy these three goals:

1. Handle any existing ipynb file correctly.
2. Present notebooks in the editor buffer as valid Python syntax.
3. Minimize the diffs applied to opened ipynb files. If you open an ipynb file in NEI and then save it, there should be no diffs. In general, the diffs you see in an ipynb file should directly correspond only to the edits you made in the NEI buffer.

As vanilla Python does not have the concept of code or markdown cells, some new conventions are required to demark these boundaries. The two conventions used to offer NEI hints about cell boundaries are:

1. Code cells

```
# In[ ]
<code cell>
```

Here all code below the prompt line is part of that code cell until a markdown cell is detected or another code prompt is used.

2. Markdown cells

```
"""
<markdown cell>
""" #:md:
```

A markdown cell is an unindented triple quoted string where the triple quotes start on a new line. The top triple must have no trailing content while the bottom boundary needs to be followed by the comment `#:md:` (after a single space) and no other trailing characters.

Triple quoted strings are *not* NEI markdown cells (making them normal Python triple quoted strings) unless the bottom boundary has the `#:md:` marker. A markdown cell is defined by these annotated lines by looking backwards for the first top `"""` boundary (again, on a newline with no trailing content).

Both these conventions are valid Python. If these hints are missing from a .py file loaded in NEI, the file can still be loaded as a notebook but information about cell boundaries will be missing.

This scheme is sufficient for most notebooks but the mapping from JSON ipynb to a Python plaintext file cannot be perfect. There are two corner cases that need to be highlighted: escaping of triple quotes in markdown cells (next section) and how the NEI annotations are handled when present within the markdown and code cells of an ipynb file.

## Escaping quotes

**SUMMARY**: Triple quotes in a markdown block are escaped in NEI when viewed in the editor buffer by converting triple double quotes (i.e `"""`) to [full width double quotes](https://www.fileformat.info/info/unicode/char/ff02/index.htm) (i.e `＂＂＂`). These are only visible in the editor buffer and not in the markdown rendering or in the saved ipynb file (they are converted back to regular triple quotes before saving). You can also escape triple quotes in the normal way (i.e using `\"\"\"`) if required in the editor buffer (to preserve valid Python syntax).

### Details and rationale

This approach places no restrictions on what strings you can use inside markdown cells as long as you don't use triple full-width double quotes. These characters are [fairly specialized and rarely used](https://en.wikipedia.org/wiki/Halfwidth_and_fullwidth_forms_(Unicode_block)) and the semantics of both the normal and full-width double quote are the same. The only time you are likely to ever see a diff in an ipynb file due to this conversion is if you copy/paste from the editor buffer into a notebook cell in classic notebook/jupyterlab and then save the file. In this case, the triple full width double quotes will (fairly harmlessly) be converted into normal double quotes upon save.


## NEI annotations inside markdown/code cells

