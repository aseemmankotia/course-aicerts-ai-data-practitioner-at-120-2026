## Chapter 4: Python for Data Science: NumPy, pandas, and Core Libraries — Practice Questions

**Q1.** A data scientist has a Python list of 10 million numbers and needs to multiply each by 2.5 as fast as possible. Which approach is BEST?

A) Convert to a NumPy array and multiply using vectorized operations
B) Use a for loop that appends results to a new list
C) Use a list comprehension to build the new list
D) Convert to a pandas Series and use .apply()

<details>
<summary>Answer</summary>

**Correct: A**

NumPy vectorized operations run as compiled C code over contiguous memory, eliminating per-element Python interpreter overhead.

**Why the others are wrong:**
- A plain for loop with append() is the slowest option — pure Python interpretation per element
- List comprehension is faster than a loop but still executes at the Python interpreter level, far slower than NumPy
- .apply() on a pandas Series still calls a Python function per element and does not vectorize

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q2.** You need to select rows from DataFrame df where 'age' > 30 AND 'city' equals 'NYC'. Which code is correct?

A) df[df['age'] > 30, df['city'] == 'NYC']
B) df.loc[df['age'] > 30 and df['city'] == 'NYC']
C) df.filter(age=30, city='NYC')
D) df.loc[(df['age'] > 30) & (df['city'] == 'NYC')]

<details>
<summary>Answer</summary>

**Correct: D**

Combining boolean masks requires the bitwise & operator with each condition wrapped in parentheses, passed to .loc.

**Why the others are wrong:**
- Tuple-style indexing with a comma like this is invalid syntax for boolean row filtering
- Using Python's 'and' on Series raises ValueError: the truth value of a Series is ambiguous
- .filter() selects columns/index labels by name pattern, not row values by condition

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q3.** A sales DataFrame has columns 'region', 'product', and 'revenue'. Which line correctly returns total revenue per region?

A) df.sort_values('region')
B) df.groupby('region')['revenue'].sum()
C) df.pivot_table(index='region')
D) df['revenue'].sum()

<details>
<summary>Answer</summary>

**Correct: B**

groupby('region') partitions rows by region, and ['revenue'].sum() aggregates only the revenue column per group.

**Why the others are wrong:**
- sort_values only reorders rows, it performs no aggregation
- pivot_table without explicit values/aggfunc will attempt to aggregate ALL numeric columns with the default mean, not a clean revenue sum
- df['revenue'].sum() collapses the entire column into one number, ignoring the region split entirely

</details>

---

**Q4.** Which pandas indexer selects data by integer position rather than by label?

A) .loc
B) .at
C) .ix
D) .iloc

<details>
<summary>Answer</summary>

**Correct: D**

.iloc is strictly integer-position based indexing, independent of the index labels.

**Why the others are wrong:**
- .loc is label-based — it uses index/column names, not positions
- .at is a label-based scalar accessor (faster single-value equivalent of .loc), still label-based
- .ix was a mixed label/position indexer but has been removed from modern pandas versions

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q5.** Which code combines two DataFrames on a shared key column, keeping only rows where the key exists in BOTH DataFrames?

A) pd.concat([df1, df2], axis=0)
B) pd.merge(df1, df2, on='key', how='inner')
C) df1.append(df2)
D) pd.merge(df1, df2, on='key', how='outer')

<details>
<summary>Answer</summary>

**Correct: B**

how='inner' is the default merge behavior and returns only rows whose key value appears in both DataFrames.

**Why the others are wrong:**
- concat stacks DataFrames along an axis; it is not a key-based join
- append() concatenates rows without matching on a key, and the method has been removed in current pandas versions
- how='outer' keeps ALL rows from both sides, filling unmatched values with NaN — not just the matches

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q6.** Given df.groupby('region').agg({'revenue':'sum','units':'mean'}), what is the result?

A) A DataFrame with revenue summed and units averaged, one row per region
B) A single combined total of revenue and units added together
C) An error, because groupby requires a single aggregation function for all columns
D) A Series containing only the summed revenue

<details>
<summary>Answer</summary>

**Correct: A**

Passing a dict to .agg() applies a distinct aggregation function per specified column and returns a DataFrame indexed by the group key.

**Why the others are wrong:**
- Each column's statistic is computed independently per group, they are not combined into one number
- Dict-based per-column aggregation is explicitly supported syntax in pandas, not an error
- .agg() with a dict of multiple columns returns a DataFrame, not a Series, and units would not be silently dropped

</details>

---

**Q7.** Which parameter in pd.read_csv() sets the first column of the file as the DataFrame's row labels instead of loading it as a regular column?

A) header=0
B) usecols=[0]
C) names=['index']
D) index_col=0

<details>
<summary>Answer</summary>

**Correct: D**

index_col=0 tells pandas to use column 0 as the row index rather than as a data column.

**Why the others are wrong:**
- header specifies which row of the file contains column names, not which column becomes the index
- usecols restricts which columns are loaded at all, it does not designate an index
- names manually assigns column header labels, it does not set the index

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q8.** What is the key difference between a Python list and a NumPy array regarding data types?

A) Lists can store mixed data types; NumPy arrays require a single homogeneous dtype for vectorized speed
B) Both lists and arrays require all elements to share one identical data type
C) NumPy arrays always internally store elements as strings
D) Python lists are always faster than NumPy arrays for numerical operations

<details>
<summary>Answer</summary>

**Correct: A**

Lists allow heterogeneous element types; NumPy enforces a single dtype across the array, which is what enables fast contiguous-memory vectorized operations.

**Why the others are wrong:**
- Lists explicitly do NOT require identical types — that is a list/array distinction, not a shared rule
- NumPy infers dtype from the data (int64, float64, etc.); strings are only used when the dtype is explicitly object/str
- NumPy is faster for numerical work due to contiguous memory and compiled vectorized operations

</details>

---

