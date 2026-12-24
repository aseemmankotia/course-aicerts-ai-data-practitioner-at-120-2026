## Chapter 4 Cheat Sheet: NumPy, pandas & Core Libraries

### NumPy vs Python List
| Feature | Python List | NumPy Array |
|---|---|---|
| Data types | Mixed allowed | Single homogeneous dtype |
| Element ops | Python-level loop | Vectorized (compiled C) |
| Speed on large data | Slow | 10x–100x faster |
| Memory layout | Scattered objects | Contiguous block |

**Exam note:** Vectorization = apply operation to whole array at once, no explicit loop. `arr * 2` not `[x*2 for x in arr]`.

### .loc vs .iloc vs .at
| Indexer | Basis | Slice behavior | Use case |
|---|---|---|---|
| .loc | Label | Inclusive of end label | Filter by name/condition |
| .iloc | Integer position | Exclusive of end (like Python) | Position-based access |
| .at | Label, scalar only | N/A | Fast single-cell get/set |

**Common trap:** `and`/`or` on boolean Series → ValueError. Use `&` / `|` with parentheses: `df.loc[(df.a>1) & (df.b<5)]`

### groupby + agg
```python
df.groupby('region')['revenue'].sum()
df.groupby('region').agg({'revenue':'sum','units':'mean'})
```
Supported agg strings: `'sum'`, `'mean'`, `'count'`, `'min'`, `'max'`, `'std'`.

### Merge / Join
| how | Result |
|---|---|
| inner (default) | Matching keys only |
| outer | All rows both sides, NaN for gaps |
| left | All rows from left df |
| right | All rows from right df |
```python
pd.merge(df1, df2, on='key', how='inner')
```
`pd.concat([df1, df2])` stacks rows/columns — NOT a key-based join.

### read_csv / to_csv key params
| Param | Purpose |
|---|---|
| header=0 | Row used as column names |
| index_col=0 | Column used as row index |
| usecols=[...] | Restrict which columns load |
| names=[...] | Manually assign column names |
`df.to_csv('out.csv', index=False)` — exam tests remembering `index=False` to avoid writing an extra unnamed index column.

### Comprehensions
```python
[x**2 for x in lst if x % 2 == 0]      # list comprehension
{k: v*2 for k, v in d.items()}         # dict comprehension
```
Faster than manual loops, but still slower than NumPy vectorized ops on large numeric arrays.

### Quick Decision Rules
- Need raw numeric speed on homogeneous data → **NumPy array**
- Need labeled, heterogeneous tabular data with grouping/joins → **pandas DataFrame**
- Selecting by column/row NAME → **.loc**
- Selecting by position INDEX → **.iloc**
- Combining two tables on a key → **merge**, not concat
