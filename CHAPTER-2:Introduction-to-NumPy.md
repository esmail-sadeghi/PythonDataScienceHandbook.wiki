# CHAPTER 2:Introduction to NumPy

## A Python Integer Is More Than Just an Integer

- The standard Python implementation is written in C. This means that every Python
object is simply a cleverly disguised C structure, which contains not only its value, but
other information as well.

## A Python List Is More Than Just a List

- Let’s consider now what happens when we use a Python data structure that holds
many Python objects. The standard mutable multielement container in Python is the
list. 

## A Python List Is More Than Just a List

## Fixed-Type Arrays in Python

- Python offers several different options for storing data in efficient, fixed-type data
buffers. The built-in array module (available since Python 3.3) can be used to create
dense arrays of a uniform type

## NumPy Standard Data Types

- NumPy arrays contain values of a single type, so it is important to have detailed
knowledge of those types and their limitations. Because NumPy is built in C, the
types will be familiar to users of C, Fortran, and other related languages.

## The Basics of NumPy Arrays

## NumPy Array Attributes

- First let’s discuss some useful array attributes. We’ll start by defining three random
arrays: a one-dimensional, two-dimensional, and three-dimensional array. We’ll use
NumPy’s random number generator, which we will seed with a set value in order to
ensure that the same random arrays are generated each time this code is run

## Array Indexing: Accessing Single Elements

- If you are familiar with Python’s standard list indexing, indexing in NumPy will feel
quite familiar. In a one-dimensional array, you can access the ith value (counting from
zero) by specifying the desired index in square brackets

## Array Slicing: Accessing Subarrays

- Just as we can use square brackets to access individual array elements, we can also use
them to access subarrays with the slice notation, marked by the colon (:) character.

## Reshaping of Arrays

- Another useful type of operation is reshaping of arrays. The most flexible way of
doing this is with the reshape() method. 

## Array Concatenation and Splitting

- All of the preceding routines worked on single arrays. It’s also possible to combine
multiple arrays into one, and to conversely split a single array into multiple arrays

## Computation on NumPy Arrays: Universal Functions

- Up until now, we have been discussing some of the basic nuts and bolts of NumPy; in
the next few sections, we will dive into the reasons that NumPy is so important in the
Python data science world. Namely, it provides an easy and flexible interface to opti
mized computation with arrays of data.
Computation on NumPy arrays can be very fast, or it can be very slow. The key to
making it fast is to use vectorized operations, generally implemented through Num
Py’s universal functions (ufuncs). This section motivates the need for NumPy’s ufuncs,
which can be used to make repeated calculations on array elements much more effi
cient. It then introduces many of the most common and useful arithmetic ufuncs
available in the NumPy package.

## The Slowness of Loops

- Python’s default implementation (known as CPython) does some operations very
slowly. This is in part due to the dynamic, interpreted nature of the language: the fact
that types are flexible, so that sequences of operations cannot be compiled down to
efficient machine code as in languages like C and Fortran. 

## Introducing UFuncs

- For many types of operations, NumPy provides a convenient interface into just this
kind of statically typed, compiled routine. This is known as a vectorized operation.

## Exploring NumPy’s UFuncs

- Ufuncs exist in two flavors: unary ufuncs, which operate on a single input, and binary
ufuncs, which operate on two inputs.

## Aggregations: Min, Max, and Everything in Between

- Often when you are faced with a large amount of data, a first step is to compute sum
mary statistics for the data in question. Perhaps the most common summary statistics
are the mean and standard deviation, which allow you to summarize the “typical” val
ues in a dataset, but other aggregates are useful as well (the sum, product, median,
minimum and maximum, quantiles, etc.).NumPy has fast built-in aggregation functions for working on arrays

## Summing the Values in an Array

- As a quick example, consider computing the sum of all values in an array. Python
itself can do this using the built-in sum function

## Minimum and Maximum

- Similarly, Python has built-in min and max functions, used to find the minimum value
and maximum value of any given array

## Computation on Arrays: Broadcasting

- Another means of vectoriz
ing operations is to use NumPy’s broadcasting functionality. Broadcasting is simply a
set of rules for applying binary ufuncs (addition, subtraction, multiplication, etc.) on
arrays of different sizes.

## Rules of Broadcasting

- Broadcasting in NumPy follows a strict set of rules to determine the interaction
between the two arrays:
• Rule 1: If the two arrays differ in their number of dimensions, the shape of the
one with fewer dimensions is padded with ones on its leading (left) side.
• Rule 2: If the shape of the two arrays does not match in any dimension, the array
with shape equal to 1 in that dimension is stretched to match the other shape.
• Rule 3: If in any dimension the sizes disagree and neither is equal to 1, an error is
raised.

## Comparisons, Masks, and Boolean Logic

- This section covers the use of Boolean masks to examine and manipulate values
within NumPy arrays. Masking comes up when you want to extract, modify, count, or
otherwise manipulate values in an array based on some criterion

## Comparison Operators as ufuncs

- In “Computation on NumPy Arrays: Universal Functions” on page 50 we introduced
ufuncs, and focused in particular on arithmetic operators. We saw that using +, -, *, /,and others on arrays leads to element-wise operations. NumPy also implements com
parison operators such as < (less than) and > (greater than) as element-wise ufuncs.
The result of these comparison operators is always an array with a Boolean data type.

## Modifying Values with Fancy Indexing

- Just as fancy indexing can be used to access parts of an array, it can also be used to
modify parts of an array. 

## Fast Sorting in NumPy: np.sort and np.argsort

- Although Python has built-in sort and sorted functions to work with lists, we won’t
discuss them here because NumPy’s np.sort function turns out to be much more efficient and useful for our purposes. By default np.sort uses an �N log N, quick
sort algorithm, though mergesort and heapsort are also available. For most applica
tions, the default quicksort is more than sufficient.
To return a sorted version of the array without modifying the input, you can use
np.sor

## Partial Sorts: Partitioning

- Sometimes we’re not interested in sorting the entire array, but simply want to find the
K smallest values in the array. NumPy provides this in the np.partition function.
np.partition takes an array and a number K; the result is a new array with the small
est K values to the left of the partition, and the remaining values to the right, in arbi
trary order

## Creating Structured Arrays

- Structured array data types can be specified in a number of ways. 

## More Advanced Compound Types

- It is possible to define even more advanced compound types. For example, you can
create a type where each element contains an array or matrix of values.

## RecordArrays: Structured Arrays with a Twist

- NumPy also provides the np.recarray class, which is almost identical to the struc
tured arrays just described, but with one additional feature: fields can be accessed as
attributes rather than as dictionary keys.