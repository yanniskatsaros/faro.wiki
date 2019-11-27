Prior to the first (`0.1.0`) release of the `faro` package, at a high level, the goal is to implement the following features:
* Native, lightweight IO functionality with support for delimited text files such as CSV, TSV, TXT etc.
* `pandas` is _not_ a core dependency for the underlying implementation of the package.
* Optional conversion of a `faro.Table` to a `numpy.ndarray` or `pandas.DataFrame`

## Parsers
The following is a rough guideline of milestones required to achieve a minimum viable product for any I/O operations.
* `faro.database.add_table` will accept various file types, and decide in which parser to use according to the file extension. An optional `parser` keyword argument can be supplied to override the default behavior.
* Build a set of parsers that will support the `add_table` function. The main emphasis is reading and parsing delimited text files such as CSV, TSV etc. Next priority will be for less common filetypes such as JSON, HTML etc.
* Each parser will be written in pure Python. However, if the need arises in the future, they can be re-written in Cython (or perhaps even C, or C++ depending on what is easiest to package/deploy for us as developers and install for the end user.)
* Draw inspiration from the following `pandas` documentation pages:
    - [Parsers and I/O Reference](https://pandas.pydata.org/pandas-docs/stable/reference/io.html)
    - [`read_csv` Documentation](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html)
    - [I/O Tools User Guide](https://pandas.pydata.org/pandas-docs/stable/user_guide/io.html)