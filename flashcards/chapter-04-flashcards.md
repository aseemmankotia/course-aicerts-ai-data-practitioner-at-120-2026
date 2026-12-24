## Chapter 4: Python for Data Science: NumPy, pandas, and Core Libraries — Flashcards

| # | Front (Question) | Back (Answer) |
|---|-----------------|---------------|
| 1 | NumPy array vs Python list — data type requirement? | NumPy arrays require a single homogeneous dtype, enabling vectorized C-level operations. Lists can mix types but lose that speed. Exam tip: homogeneous dtype is why NumPy outperforms lists numerically. |
| 2 | .loc vs .iloc — core difference? | .loc selects by LABEL (index/column name); .iloc selects by INTEGER POSITION. Exam tip: df.loc[0:5] is label-inclusive of 5; df.iloc[0:5] excludes position 5 (standard slicing). |
| 3 | Syntax to filter rows on multiple boolean conditions in pandas | df.loc[(cond1) & (cond2)] — use & / \| (not 'and'/'or') with each condition parenthesized. Exam tip: 'and' raises ValueError: truth value of a Series is ambiguous. |
| 4 | pd.merge() how= parameter — valid values? | 'inner' (matches only, default), 'outer' (all rows, NaN for gaps), 'left' (all from left df), 'right' (all from right df). Exam tip: default is 'inner' if how= is omitted. |
| 5 | What does .groupby('x').agg({'a':'sum','b':'mean'}) return? | A DataFrame indexed by group key 'x', with column 'a' summed and column 'b' averaged per group. Exam tip: dict keys = columns, dict values = aggregation function per column. |
| 6 | pd.read_csv() parameter to set a column as the row index | index_col=<name or position>. Exam tip: do not confuse with header= (which row holds column names). |
| 7 | List comprehension to square only even numbers in lst | [x**2 for x in lst if x % 2 == 0]. Exam tip: faster than a for-loop+append, but still slower than NumPy vectorization on large numeric data. |
| 8 | Dict comprehension syntax to double all values in dict d | {k: v*2 for k, v in d.items()}. Exam tip: same evaluation model as list comprehensions, just producing key-value pairs instead of list items. |
| 9 | Why is NumPy vectorization faster than a Python for-loop? | NumPy executes compiled C code over contiguous memory blocks, avoiding per-element Python interpreter overhead. Exam tip: speedups commonly range 10x–100x depending on array size/operation. |
| 10 | .at vs .loc for scalar value access | .at accesses/sets a SINGLE scalar value by label faster than .loc. Exam tip: use .at only for one-cell access, not for slices or ranges. |
| 11 | Which merge how= keeps ALL rows from both sides, filling unmatched with NaN? | how='outer'. Exam tip: 'inner' = matches only, 'outer' = union of both DataFrames' keys. |
| 12 | Convert a Python list to a NumPy array — syntax | np.array(my_list). Exam tip: resulting dtype is inferred from contents (all ints → int64; mixed int/float → float64). |
