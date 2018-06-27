Welcome to the R-Assignments wiki!
Assignment 1.1 
5. Problem Statement
1. True or False 
•	Prescriptive Analytics used to predict the future? TRUE
•	Base R Package installed automatically? TRUE
2. What is recycling of elements in a vector 
When applying an operation to two vectors that requires them to be the same length, R automatically recycles, or repeats, elements of the shorter one, until it is long enough to match the longer Vector. 
3. Example of recycling of elements
Example 1:
Suppose we have two Vectors c(1,2,4) , c(6,0,9,10,13), where the first one is shorter with only 3 elements. Now if we sum these two, we will get a warning message as follows.
> c(1,2,4) + c(6,0,9,10,13)
[1]  7  2 13 11 15
Warning message:
In c(1, 2, 4) + c(6, 0, 9, 10, 13) :  longer object length is not a multiple of shorter object length

Here R , Sum those Vectors by Recycling or repeating the elements in shorter one, until it is long enough to match the longer one as follows..

> c(1,2,4,1,2) + c(6,0,9,10,13)
[1]  7  2 13 11 15

Example 2 :
Here we will sum the an Vector with a Matrix.First we create a 3 by 2(3 rows;2 columns) Matrix as follows..
> x <- matrix(c(1,2,3,4,5,6),nrow=3,ncol=2)
or you can declare the same as follows, with only row specification, and the columns will decide by R automatically.
> x <- matrix(c(1,2,3,4,5,6),nrow=3)
> x
       [,1] [,2]
[1,]    1    4
[2,]    2    5

[3,]    3    6
The Matrices are actually long vectors. Here, x, is a 3-by-2 matrix. The Matrix actually equal to a 6 elements vector c(1,2,3,4,5,6).
Now we will add a 2 element Vector with this 6 element Matrix
> x+c(1,2)
       [,1] [,2]
[1,]    2   6
[2,]    4   6

[3,]    4   8
Now the R has Recycled or Repeated the 2 element Shorter vector until it is long enough to match the longer one, 6 element Matrix as follows.
x + c(1,2,1,2,1,2)

Also note that the vector c(1,2,1,2,1,2) was changed from a vector to a matrix having the same shape as x before the addition took place.



