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
multiple arrays into one, and to conversely split a single array into multiple arrays.