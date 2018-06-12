Matrix Multiplier - Executed with MapReduce Hadoop

Input: 2 Matrices (M and N)

Mapper: Produces a key and value for each element in the matrix. If the element is from matrix M the key will be (row of the element, column of N). If the element is from matrix N the key will be (row of M, column of the element). The value for an element of M is (M, column of the element, element). The value for the element of N is (N, row of the element, element).

Reducer: Sort the key value pairs and determine which values need to multiple together. After the multiplication it determines which ones need to be added together. The output is then written to a file.
