# CHAPTER 3:Data Manipulation with Pandas

## Introducing Pandas Objects

- At the very basic level, Pandas objects can be thought of as enhanced versions of
NumPy structured arrays in which the rows and columns are identified with labels
rather than simple integer indices. As we will see during the course of this chapter,
Pandas provides a host of useful tools, methods, and functionality on top of the basic
data structures, but nearly everything that follows will require an understanding of
what these structures are. Thus, before we go any further, let’s introduce these three
fundamental Pandas data structures: the Series, DataFrame, and Index .

## The Pandas Series Object

- A Pandas Series is a one-dimensional array of indexed data .

## Series as generalized NumPy array

- From what we’ve seen so far, it may look like the Series object is basically inter
changeable with a one-dimensional NumPy array. The essential difference is the pres
ence of the index: while the NumPy array has an implicitly defined integer index used
to access the values, the Pandas Series has an explicitly defined index associated with
the values

## Series as specialized dictionary

- In this way, you can think of a Pandas Series a bit like a specialization of a Python
dictionary. A dictionary is a structure that maps arbitrary keys to a set of arbitrary
values, and a Series is a structure that maps typed keys to a set of typed values. This
typing is important: just as the type-specific compiled code behind a NumPy array
makes it more efficient than a Python list for certain operations, the type information
of a Pandas Series makes it much more efficient than Python dictionaries for certain
operations 

## The Pandas DataFrame Object

- The next fundamental structure in Pandas is the DataFrame. Like the Series object
discussed in the previous section, the DataFrame can be thought of either as a gener
alization of a NumPy array, or as a specialization of a Python dictionary.

## The Pandas Index Object

- We have seen here that both the Series and DataFrame objects contain an explicit
index that lets you reference and modify data. This Index object is an interesting
structure in itself, and it can be thought of either as an immutable array or as an
ordered set (technically a multiset, as Index objects may contain repeated values).
Those views have some interesting consequences in the operations available on Index
objects .

## Data Indexing and Selection

- In Chapter 2, we looked in detail at methods and tools to access, set, and modify val
ues in NumPy arrays. These included indexing (e.g., arr[2, 1]), slicing (e.g., arr[:,
1:5]), masking (e.g., arr[arr > 0]), fancy indexing (e.g., arr[0, [1, 5]]), and
combinations thereof (e.g., arr[:, [1, 5]]). Here we’ll look at similar means of
accessing and modifying values in Pandas Series and DataFrame objects. If you have
used the NumPy patterns, the corresponding patterns in Pandas will feel very famil
iar, though there are a few quirks to be aware of

## Data Selection in Series

- As we saw in the previous section, a Series object acts in many ways like a one
dimensional NumPy array, and in many ways like a standard Python dictionary. If we
keep these two overlapping analogies in mind, it will help us to understand the pat
terns of data indexing and selection in these arrays

## Data Selection in DataFrame

- Recall that a DataFrame acts in many ways like a two-dimensional or structured array,
and in other ways like a dictionary of Series structures sharing the same index.
These analogies can be helpful to keep in mind as we explore data selection within
this structure

## Operating on Data in Pandas

- One of the essential pieces of NumPy is the ability to perform quick element-wise
operations, both with basic arithmetic (addition, subtraction, multiplication, etc.) and
with more sophisticated operations (trigonometric functions, exponential and loga
rithmic functions, etc.). Pandas inherits much of this functionality from NumPy, and
the ufuncs that we introduced in “Computation on NumPy Arrays: Universal Func
tions” on page 50 are key to this
Pandas includes a couple useful twists, however: for unary operations like negation
and trigonometric functions, these ufuncs will preserve index and column labels in the
output, and for binary operations such as addition and multiplication, Pandas will
automatically align indices when passing the objects to the ufunc. This means that
keeping the context of data and combining data from different sources—both poten
tially error-prone tasks with raw NumPy arrays—become essentially foolproof ones
with Pandas. We will additionally see that there are well-defined operations between
one-dimensional Series structures and two-dimensional DataFrame structures.

## Ufuncs: Index Preservation

- Because Pandas is designed to work with NumPy, any NumPy ufunc will work on
Pandas Series and DataFrame objects 

## UFuncs: Index Alignment

- For binary operations on two Series or DataFrame objects, Pandas will align indices
in the process of performing the operation.

## UFuncs: Index Alignment

- For binary operations on two Series or DataFrame objects, Pandas will align indices
in the process of performing the operation. 

## Ufuncs: Operations Between DataFrame and Series

- When you are performing operations between a DataFrame and a Series, the index
and column alignment is similarly maintained. Operations between a DataFrame and
a Series are similar to operations between a two-dimensional and one-dimensional
NumPy array. 

## Handling Missing Data

- The difference between data found in many tutorials and data in the real world is that
real-world data is rarely clean and homogeneous. In particular, many interesting
datasets will have some amount of data missing. To make matters even more compli
cated, different data sources may indicate missing data in different ways

## Trade-Offs in Missing Data Conventions

- A number of schemes have been developed to indicate the presence of missing data in
a table or DataFrame. Generally, they revolve around one of two strategies: using a
mask that globally indicates missing values, or choosing a sentinel value that indicates
a missing entry.
In the masking approach, the mask might be an entirely separate Boolean array, or it
may involve appropriation of one bit in the data representation to locally indicate the
null status of a value.

## Operating on Null Values

- As we have seen, Pandas treats None and NaN as essentially interchangeable for indi
cating missing or null values. To facilitate this convention, there are several useful
methods for detecting, removing, and replacing null values in Pandas data structures.

## MultiIndex as extra dimension

- You might notice something else here: we could easily have stored the same data
using a simple DataFrame with index and column labels. In fact, Pandas is built with
this equivalence in mind. The unstack() method will quickly convert a multiply
indexed Series into a conventionally indexed DataFrame.

## Methods of MultiIndex Creation

- The most straightforward way to construct a multiply indexed Series or DataFrame
is to simply pass a list of two or more index arrays to the constructor

## Indexing and Slicing a MultiIndex

- Indexing and slicing on a MultiIndex is designed to be intuitive, and it helps if you
think about the indices as added dimensions

## Multiply indexed Series

- Consider the multiply indexed Series of state populations 

## Rearranging Multi-Indices

- One of the keys to working with multiply indexed data is knowing how to effectively
transform the data. There are a number of operations that will preserve all the infor
mation in the dataset, but rearrange it for the purposes of various computations. 

## Sorted and unsorted indices

- Earlier, we briefly mentioned a caveat, but we should emphasize it more here. Many of
the MultiIndex slicing operations will fail if the index is not sorted. 

## dex setting and resetting

- Another way to rearrange hierarchical data is to turn the index labels into columns;
this can be accomplished with the reset_index method. Calling this on the popula
tion dictionary will result in a DataFrame with a state and year column holding the
information that was formerly in the index

## Data Aggregations on Multi-Indices

- We’ve previously seen that Pandas has built-in data aggregation methods, such as
mean(), sum(), and max(). For hierarchically indexed data, these can be passed a
level parameter that controls which subset of the data the aggregate is computed on.

## Recall: Concatenation of NumPy Arrays

- Concatenation of Series and DataFrame objects is very similar to concatenation of
NumPy arrays, which can be done via the np.concatenate function

## Simple Concatenation with pd.concat

- Pandas has a function, pd.concat(), which has a similar syntax to np.concatenate

## Duplicate indices

- One important difference between np.concatenate and pd.concat is that Pandas
concatenation preserves indices, even if the result will have duplicate indices!

## Catching the repeats as an error. 

- If you’d like to simply verify that the indices in the
result of pd.concat() do not overlap, you can specify the verify_integrity flag.
With this set to True, the concatenation will raise an exception if there are duplicate
indices.

## Ignoring the index.    

- Sometimes the index itself does not matter, and you would prefer
it to simply be ignored. You can specify this option using the ignore_index flag. With
this set to True, the concatenation will create a new integer index for the resulting
Series

## Combining Datasets: Merge and Join

- One essential feature offered by Pandas is its high-performance, in-memory join and
merge operations.

## Relational Algebra

- The behavior implemented in pd.merge() is a subset of what is known as relational
algebra, which is a formal set of rules for manipulating relational data, and forms the
conceptual foundation of operations available in most databases. The strength of the relational algebra approach is that it proposes several primitive operations, which
become the building blocks of more complicated operations on any dataset. With this
lexicon of fundamental operations implemented efficiently in a database or other pro
gram, a wide range of fairly complicated composite operations can be performed

## Categories of Joins

- The pd.merge() function implements a number of types of joins: the one-to-one,
many-to-one, and many-to-many joins. All three types of joins are accessed via an
identical call to the pd.merge() interface

## One-to-one joins

- Perhaps the simplest type of merge expression is the one-to-one join, which is in
many ways very similar to the column-wise concatenation seen in “Combining Data
sets: Concat and Append

## Many-to-one joins

- Many-to-one joins are joins in which one of the two key columns contains duplicate
entries. For the many-to-one case, the resulting DataFrame will preserve those dupli
cate entries as appropriate. 

## Many-to-many joins

- Many-to-many joins are a bit confusing conceptually, but are nevertheless well
defined. If the key column in both the left and right array contains duplicates, then
the result is a many-to-many merge. 

## Specification of the Merge Key

- We’ve already seen the default behavior of pd.merge(): it looks for one or more
matching column names between the two inputs, and uses this as the key. However,
often the column names will not match so nicely, and pd.merge() provides a variety
of options for handling this.

## The on keyword

- Most simply, you can explicitly specify the name of the key column using the on key
word, which takes a column name or a list of column names

## The left_on and right_on keywords

- At times you may wish to merge two datasets with different column names; for exam
ple, we may have a dataset in which the employee name is labeled as “name” rather
than “employee”. In this case, we can use the left_on and right_on keywords to
specify the two column names

## The left_index and right_index keywords

- Sometimes, rather than merging on a column, you would instead like to merge on an
index

## Specifying Set Arithmetic for Joins

- In all the preceding examples we have glossed over one important consideration in
performing a join: the type of set arithmetic used in the join. This comes up when a
value appears in one key column but not the other

## Overlapping Column Names: The suffixes Keyword

- Finally, you may end up in a case where your two input DataFrames have conflicting
column names.

## Example: US States Data

- Mergent sources. Here we will consider an example of some data about US e and join operations come up most often when one is combining data from dif
ferstates and
their populations. 

## Aggregation and Grouping

- An essential piece of analysis of large data is efficient summarization: computing
aggregations like sum(), mean(), median(), min(), and max(), in which a single num
ber gives insight into the nature of a potentially large dataset

## Planets Data

- Here we will use the Planets dataset, available via the Seaborn package . It gives information on planets that astronomers
have discovered around other stars (known as extrasolar planets or exoplanets for
short). It can be downloaded with a simple Seaborn command

## Simple Aggregation in Pandas

- Earlier we explored some of the data aggregations available for NumPy arrays. As with a one
dimensional NumPy array, for a Pandas Series the aggregates return a single value

## GroupBy: Split, Apply, Combine

- Simple aggregations can give you a flavor of your dataset, but often we would prefer
to aggregate conditionally on some label or index: this is implemented in the so
called groupby operation. The name “group by” comes from a command in the SQL
database language, but it is perhaps more illuminative to think of it in the terms first
coined by Hadley Wickham of Rstats fame: split, apply, combine.

## Split, apply, combine

- A canonical example of this split-apply-combine operation, where the "apply" is a
summation aggregation
 makes clear what the GroupBy accomplishes:
• The split step involves breaking up and grouping a DataFrame depending on the
value of the specified key.
• The apply step involves computing some function, usually an aggregate, transfor
mation, or filtering, within the individual groups.
• The combine step merges the results of these operations into an output array.

## The GroupBy object

- The GroupBy object is a very flexible abstraction. In many ways, you can simply treat
it as if it’s a collection of DataFrames, and it does the difficult things under the hood.
Let’s see some examples using the Planets data.
Perhaps the most important operations made available by a GroupBy are aggregate,
filter, transform, and apply. We’ll discuss each of these more fully in "Aggregate, filter,
transform, apply" , but before that let’s introduce some of the other func
tionality that can be used with the basic GroupBy operation.

## Column indexing.    

- The GroupBy object supports column indexing in the same way as
the DataFrame, and returns a modified GroupBy object.

## Iteration over groups.   

- The GroupBy object supports direct iteration over the groups,
returning each group as a Series or DataFrame

## Dispatch methods.
- Through some Python class magic, any method not explicitly
implemented by the GroupBy object will be passed through and called on the groups,
whether they are DataFrame or Series objects. For example, you can use the 
describe() method of DataFrames to perform a set of aggregations that describe each
group in the data

## Aggregate, filter, transform, apply

- The preceding discussion focused on aggregation for the combine operation, but
there are more options available. In particular, GroupBy objects have aggregate(),
filter(), transform(), and apply() methods that efficiently implement a variety of
useful operations before combining the grouped data.

## Aggregation. 

- We’re now familiar with GroupBy aggregations with sum(), median(),
and the like, but the aggregate() method allows for even more flexibility. It can take
a string, a function, or a list thereof, and compute all the aggregates at once. 

## Filtering.    

- A filtering operation allows you to drop data based on the group proper
ties. 

## Transformation.

- While aggregation must return a reduced version of the data, trans
formation can return some transformed version of the full data to recombine. For
such a transformation, the output is the same shape as the input. A common example
is to center the data by subtracting the group-wise mean

## The apply() method.

- The apply() method lets you apply an arbitrary function to the
group results. The function should take a DataFrame, and return either a Pandas
object (e.g., DataFrame, Series) or a scalar; the combine operation will be tailored to
the type of output returned.

## Specifying the split key

- In the simple examples presented before, we split the DataFrame on a single column
name. This is just one of many options by which the groups can be defined, and we’ll
go through some other options for group specification here.

## A list, array, series, or index providing the grouping keys. 

- The key can be any series or list
with a length matching that of the DataFrame.

## A dictionary or series mapping index to group.

- Another method is to provide a dictionary
that maps index values to the group keys .

## Any Python function.

- Similar to mapping, you can pass any Python function that will
input the index value and output the group

## A list of valid keys. 
   
- Further, any of the preceding key choices can be combined to
group on a multi-index

## Grouping example

- As an example of this, in a couple lines of Python code we can put all these together
and count discovered planets by method and by decade

## Pivot Tables

- We have seen how the GroupBy abstraction lets us explore relationships within a data
set. A pivot table is a similar operation that is commonly seen in spreadsheets and
other programs that operate on tabular data. The pivot table takes simple column
wise data as input, and groups the entries into a two-dimensional table that provides
a multidimensional summarization of the data. The difference between pivot tables
and GroupBy can sometimes cause confusion; it helps me to think of pivot tables as
essentially a multidimensional version of GroupBy aggregation. That is, you split
apply-combine, but both the split and the combine happen across not a one
dimensional index, but across a two-dimensional grid.

## Motivating Pivot Tables

- For the examples in this section, we’ll use the database of passengers on the Titanic,
available through the Seaborn library 

## Pivot Tables by Hand

- To start learning more about this data, we might begin by grouping it according to
gender, survival status, or some combination thereof. If you have read the previous
section, you might be tempted to apply a GroupBy operation

## Pivot Table Syntax

- Here is the equivalent to the preceding operation using the pivot_table method of
DataFrames

## Multilevel pivot tables

- Just as in the GroupBy, the grouping in pivot tables can be specified with multiple lev
els, and via a number of options. For example, we might be interested in looking at
age as a third dimension. 

## Additional pivot table options

- The full call signature of the pivot_table method of DataFrames is as follows

## Further data exploration

- Though this doesn’t necessarily relate to the pivot table, there are a few more interest
ing features we can pull out of this dataset using the Pandas tools covered up to this
point. We must start by cleaning the data a bit, removing outliers caused by mistyped
dates (e.g., June 31st) or missing values (e.g., June 99th). One easy way to remove
these all at once is to cut outliers; we’ll do this via a robust sigma-clipping operation

## Vectorized String Operations

- One strength of Python is its relative ease in handling and manipulating string data.
Pandas builds on this and provides a comprehensive set of vectorized string operations
that become an essential piece of the type of munging required when one is working
with (read: cleaning up) real-world data. In this section, we’ll walk through some of
the Pandas string operations, and then take a look at using them to partially clean up
a very messy dataset of recipes collected from the Internet.

## Introducing Pandas String Operations

- We saw in previous sections how tools like NumPy and Pandas generalize arithmetic
operations so that we can easily and quickly perform the same operation on many
array elements.

## Tables of Pandas String Methods

- If you have a good understanding of string manipulation in Python, most of Pandas’
string syntax is intuitive enough that it’s probably sufficient to just list a table of avail
able methods; we will start with that here, before diving deeper into a few of the sub
tleties.

## Methods similar to Python string methods

- Nearly all Python’s built-in string methods are mirrored by a Pandas vectorized string
method. Here is a list of Pandas str methods that mirror Python string methods

## Methods using regular expressions

- In addition, there are several methods that accept regular expressions to examine the
content of each string element, and follow some of the API conventions of Python’s
built-in re module 

## Miscellaneous methods

- Finally, there are some miscellaneous methods that enable other convenient opera
tions

##  Vectorized item access and slicing.

-  The get() and slice() operations, in particular,
enable vectorized element access from each array. For example, we can get a slice of
the first three characters of each array using str.slice(0, 3). Note that this behav
ior is also available through Python’s normal indexing syntax—for example,
df.str.slice(0, 3) is equivalent to df.str[0:3]

## Example: Recipe Database

- These vectorized string operations become most useful in the process of cleaning up
messy, real-world data. Here I’ll walk through an example of that, using an open
recipe database compiled from various sources on the Web. Our goal will be to parse
the recipe data into ingredient lists, so we can quickly find a recipe based on some
ingredients we have on hand.

## A simple recipe recommender

- Let’s go a bit further, and start working on a simple recipe recommendation system:
given a list of ingredients, find a recipe that uses all those ingredients. While concep
tually straightforward, the task is complicated by the heterogeneity of the data: there
is no easy operation, for example, to extract a clean list of ingredients from each row.
So we will cheat a bit: we’ll start with a list of common ingredients, and simply search
to see whether they are in each recipe’s ingredient list. For simplicity, let’s just stick
with herbs and spices for the time being

## Working with Time Series

- Pandas was developed in the context of financial modeling, so as you might expect, it
contains a fairly extensive set of tools for working with dates, times, and time
indexed data. Date and time data comes in a few flavors, which we will discuss here:
• Time stamps reference particular moments in time (e.g., July 4th, 2015, at 7:00
a.m.).
• Time intervals and periods reference a length of time between a particular begin
ning and end point—for example, the year 2015. Periods usually reference a spe
cial case of time intervals in which each interval is of uniform length and does
not overlap (e.g., 24 hour-long periods constituting days).
• Time deltas or durations reference an exact length of time (e.g., a duration of
22.56 seconds).
In this section, we will introduce how to work with each of these types of date/time
data in Pandas. This short section is by no means a complete guide to the time series
tools available in Python or Pandas, but instead is intended as a broad overview of
how you as a user should approach working with time series. We will start with a
brief discussion of tools for dealing with dates and times in Python, before moving
more specifically to a discussion of the tools provided by Pandas. After listing some
resources that go into more depth, we will review some short examples of working
with time series data in Pandas.

## Dates and Times in Python

- The Python world has a number of available representations of dates, times, deltas,
and timespans. While the time series tools provided by Pandas tend to be the most
useful for data science applications, it is helpful to see their relationship to other
packages used in Python.

## Native Python dates and times: datetime and dateutil

- Python’s basic objects for working with dates and times reside in the built-in date
time module. Along with the third-party dateutil module, you can use it to quickly
perform a host of useful functionalities on dates and times. 

## Typed arrays of times: NumPy’s datetime64

- The weaknesses of Python’s datetime format inspired the NumPy team to add a set of
native time series data type to NumPy. The datetime64 dtype encodes dates as 64-bit
integers, and thus allows arrays of dates to be represented very compactly. The date
time64 requires a very specific input format

## Dates and times in Pandas: Best of both worlds

- Pandas builds upon all the tools just discussed to provide a Timestamp object, which
combines the ease of use of datetime and dateutil with the efficient storage and
vectorized interface of numpy.datetime64. From a group of these Timestamp objects,
Pandas can construct a DatetimeIndex that can be used to index data in a Series or
DataFrame;

## Dates and times in Pandas: Best of both worlds

- Pandas builds upon all the tools just discussed to provide a Timestamp object, which
combines the ease of use of datetime and dateutil with the efficient storage and
vectorized interface of numpy.datetime64. From a group of these Timestamp objects,
Pandas can construct a DatetimeIndex that can be used to index data in a Series or
DataFrame; we’ll see many examples of this below.

## Pandas Time Series: Indexing by Time

- Where the Pandas time series tools really become useful is when you begin to index
data by timestamps. For example, we can construct a Series object that has time
indexed data:

## Pandas Time Series Data Structures

This section will introduce the fundamental Pandas data structures for working with
time series data:

• For time stamps, Pandas provides the Timestamp type. As mentioned before, it is
essentially a replacement for Python’s native datetime, but is based on the more
efficient numpy.datetime64 data type. The associated index structure is
DatetimeIndex.
• For time periods, Pandas provides the Period type. This encodes a fixed
frequency interval based on numpy.datetime64. The associated index structure is
PeriodIndex.
• For time deltas or durations, Pandas provides the Timedelta type. Timedelta is a
more efficient replacement for Python’s native datetime.timedelta type, and is
based on numpy.timedelta64. The associated index structure is TimedeltaIndex.

## Regular sequences: pd.date_range()

- To make the creation of regular date sequences more convenient, Pandas offers a few
functions for this purpose: pd.date_range() for timestamps, pd.period_range() for
periods, and pd.timedelta_range() for time deltas. We’ve seen that Python’s range() and NumPy’s np.arange() turn a startpoint, endpoint, and optional stepsize
into a sequence. Similarly, pd.date_range() accepts a start date, an end date, and an
optional frequency code to create a regular sequence of dates. 

## Frequencies and Offsets

- Fundamental to these Pandas time series tools is the concept of a frequency or date
offset. Just as we saw the D (day) and H (hour) codes previously, we can use such codes
to specify any desired frequency spacing. 

## Resampling, Shifting, and Windowing

- The ability to use dates and times as indices to intuitively organize and access data is
an important piece of the Pandas time series tools. The benefits of indexed data in
general (automatic alignment during operations, intuitive data slicing and access,
etc.) still apply, and Pandas provides several additional time series–specific
operations.

## Resampling and converting frequencies

- One common need for time series data is resampling at a higher or lower frequency.
You can do this using the resample() method, or the much simpler asfreq() method. The primary difference between the two is that resample() is fundamentally
a data aggregation, while asfreq() is fundamentally a data selection.

## Time-shifts

- Another common time series–specific operation is shifting of data in time. Pandas
has two closely related methods for computing this: shift() and tshift(). In short,
the difference between them is that shift() shifts the data, while tshift() shifts the
index. In both cases, the shift is specified in multiples of the frequency.

## Rolling windows

- Rolling statistics are a third type of time series–specific operation implemented by
Pandas. These can be accomplished via the rolling() attribute of Series and Data
Frame objects, which returns a view similar to what we saw with the groupby opera
tion. This rolling view makes available
a number of aggregation operations by default.

## Visualizing the data

- We can gain some insight into the dataset by visualizing it.

## High-Performance Pandas: eval() and query()

- As we’ve already seen in previous chapters, the power of the PyData stack is built
upon the ability of NumPy and Pandas to push basic operations into C via an intu
itive syntax: examples are vectorized/broadcasted operations in NumPy, and
grouping-type operations in Pandas. While these abstractions are efficient and effec tive for many common use cases, they often rely on the creation of temporary inter
mediate objects, which can cause undue overhead in computational time and
memory use.
As of version 0.13 (released January 2014), Pandas includes some experimental tools
that allow you to directly access C-speed operations without costly allocation of inter
mediate arrays. These are the eval() and query() functions, which rely on the
Numexpr package.

## Motivating query() and eval(): Compound Expressions

- We’ve seen previously that NumPy and Pandas support fast vectorized operations

## pandas.eval() for Efficient Operations

- The eval() function in Pandas uses string expressions to efficiently compute opera
tions using DataFrames.

## Operations supported by pd.eval()

- As of Pandas v0.16, pd.eval() supports a wide range of operations. To demonstrate
these, we’ll use the following integer DataFrames:

## Arithmetic operators.    

- pd.eval() supports all arithmetic operators.

## Comparison operators.    

- chained expressions:pd.eval() supports all comparison operators, including

## Bitwise operators.    

- pd.eval() supports the & and | bitwise operators

## Object attributes and indices.    

- pd.eval() supports access to object attributes via the
obj.attr syntax, and indexes via the obj[index] syntax

## Other operations.    

- Other operations, such as function calls, conditional statements,
loops, and other more involved constructs, are currently not implemented in
pd.eval(). If you’d like to execute these more complicated types of expressions, you
can use the Numexpr library itself.

## DataFrame.eval() for Column-Wise Operations

- Just as Pandas has a top-level pd.eval() function, DataFrames have an eval()
method that works in similar ways. The benefit of the eval() method is that columns
can be referred to by name.

## Assignment in DataFrame.eval()

- In addition to the options just discussed, DataFrame.eval() also allows assignment
to any column. Let’s use the DataFrame from before, which has columns 'A', 'B', and
'C'

## Local variables in DataFrame.eval()

- The DataFrame.eval() method supports an additional syntax that lets it work with
local Python variables.

## DataFrame.query() Method

- The DataFrame has another method based on evaluated strings, called the query()
method. 

## Performance: When to Use These Functions

- When considering whether to use these functions, there are two considerations: com
putation time and memory use. Memory use is the most predictable aspect. As already
mentioned, every compound expression involving NumPy arrays or Pandas Data
Frames will result in implicit creation of temporary arrays