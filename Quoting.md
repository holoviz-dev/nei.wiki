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

A markdown cell is an unintended triple quoted string where the triple quotes start on a new line. The top triple must have no trailing content while the bottom boundary needs to be followed by the comment `#:md:` (after a single space) and no other trailing characters.

Triple quoted strings are *not* NEI markdown cells (making them normal Python triple quoted strings) unless the bottom boundary has the `#:md:` marker. A markdown cell is defined by these annotated lines by looking backwards for the first top `"""` boundary (again, on a newline with no trailing content).

Both these conventions are valid Python. If these hints are missing from a .py file loaded in NEI, the file can still be loaded as a notebook but information about cell boundaries will be missing.

This scheme is sufficient for most notebooks but the mapping from JSON ipynb to a Python plaintext file cannot be perfect. There are two corner cases that need to be highlighted: escaping of triple quotes in markdown cells (next section) and how the NEI annotations are handled when present within the markdown and code cells of an ipynb file.

## Escaping quotes

* **SUMMARY**: Triple quotes in a markdown block are escaped in NEI when viewed in the editor buffer. The only transformation NEI will apply to existing ipynb files are to any escaped triple quotes (i.e `\\"\\"\\"` present in markdown cells) which always will be unescaped. The rendered markdown display is unaffected  by this change and the string `\\"\\"\\"` is unnecessary anyway.*

The three goals above are generally satisfiable except for one caveat relating to point 3: any triple quotes within markdown cells are escaped by NEI in the editor buffer and unescaped upon save.

### Details and rationale

In particular, if the string """ appears in a markdown cell, it is escaped when viewed in the editor buffer as \\\"\\\"\\\" to ensure the cell is valid Python syntax (you don't want to end the triple quoted string due to something it contains). Normal rendering of markdown shows this escaped string as """ (i.e """ and \\\"\\\"\\\" render identically in Markdown) and NEI unescapes this change upon saving ipynb, satisfying all three criteria above, even if triple quoted strings (""") appear in markdown cells.

However it unescapes *all* instances of \\\"\\\"\\\" back to """ and there is no way to tell which of these strings were escaped by NEI and which of these strings were part of the original source. This means that if you open an ipynb file with markdown cells originally containing the string \\\"\\\"\\\" in NEI and immediately save, you will see a diff where the slashes are removed (these escaped strings are replaced with """).

Although goal 3 is violated in this specific circumstance, it is not a problem in practice because 1) markdown renders \\\"\\\"\\\" and """ identically so there is no reason to use the former when the latter is more natural and shorter 2) the third goal is less important than the first two - minimal diffs are definitely helpful but not critical 3) it doesn't matter to correctness whether these unnecessary diffs are saved or discarded (though saving them will avoid unnecessary diffs the next time the file is edited with NEI)

## NEI annotations inside markdown/code cells

