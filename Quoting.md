NEI always tries to satisfy these three goals:

1. Handle any existing ipynb file correctly.
2. Present notebooks in the editor buffer as valid Python syntax.
3. Minimize the diffs applied to opened ipynb files. If you open an ipynb file in NEI and then save it, there should be no diffs. In general, the diffs you see in an ipynb file should directly correspond only to the edits you made in the NEI buffer.

These three goals are generally satisfiable with one caveat relating to point 3 and the triple quote syntax used to denote markdown cells.

In particular, if the string """ appears in a markdown cell, it is escaped when viewed in the editor buffer as \\\"\\\"\\\" to ensure the cell is valid Python syntax (you don't want to end the triple quoted string due to something it contains). Normal rendering of markdown shows this escaped string as """ (i.e """ and \\\"\\\"\\\" render identically in Markdown) and NEI unescapes this change upon saving ipynb, satisfying all three criteria above, even if triple quoted strings (""") appear in markdown cells.

However it unescapes *all* instances of \\\"\\\"\\\" back to """ and there is no way to tell which of these strings were escaped by NEI and which of these strings were part of the original source. This means that if you open an ipynb file with markdown cells originally containing the string \\\"\\\"\\\" in NEI and immediately save, you will see a diff where the slashes are removed (these escaped strings are replaced with """).

Although goal 3 is violated in this specific circumstance, it is not a problem in practice because 1) markdown renders \\\"\\\"\\\" and """ identically so there is no reason to use the former when the latter is more natural and shorter 2) the third goal is less important than the first two - minimal diffs are definitely helpful but not critical 3) it doesn't matter to correctness whether these unnecessary diffs are saved or discarded (though saving them will avoid unnecessary diffs the next time the file is edited with NEI)

