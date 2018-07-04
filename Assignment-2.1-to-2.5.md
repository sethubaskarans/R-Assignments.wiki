Assignment 2.1
1. How to Import SAS XPORT files into R with the foreign package? 
> install.packages("foreign")
trying URL 'https://cran.rstudio.com/bin/windows/contrib/3.5/foreign_0.8-70.zip'
Content type 'application/zip' length 324659 bytes (317 KB)
downloaded 317 KB

package ‘foreign’ successfully unpacked and MD5 sums checked

The downloaded binary packages are in
	C:\Users\Baskaran.sethumadhav\AppData\Local\Temp\Rtmp2bRxmw\downloaded_packages
> library(foreign)
> read.xport("test.xpt")

Arguments
file character variable with the name of the file to read. The file must be in SAS
XPORT format.

2.How to Import SAS Files into R with the Haven package? 
> install.packages("haven")
also installing the dependencies ‘forcats’, ‘hms’, ‘readr’

trying URL 'https://cran.rstudio.com/bin/windows/contrib/3.5/forcats_0.3.0.zip'
Content type 'application/zip' length 209507 bytes (204 KB)
downloaded 204 KB

trying URL 'https://cran.rstudio.com/bin/windows/contrib/3.5/hms_0.4.2.zip'
Content type 'application/zip' length 55946 bytes (54 KB)
downloaded 54 KB

trying URL 'https://cran.rstudio.com/bin/windows/contrib/3.5/readr_1.1.1.zip'
Content type 'application/zip' length 1377957 bytes (1.3 MB)
downloaded 1.3 MB

trying URL 'https://cran.rstudio.com/bin/windows/contrib/3.5/haven_1.1.2.zip'
Content type 'application/zip' length 990122 bytes (966 KB)
downloaded 966 KB

package ‘forcats’ successfully unpacked and MD5 sums checked
package ‘hms’ successfully unpacked and MD5 sums checked
package ‘readr’ successfully unpacked and MD5 sums checked
package ‘haven’ successfully unpacked and MD5 sums checked

The downloaded binary packages are in
	C:\Users\Baskaran.sethumadhav\AppData\Local\Temp\Rtmp2bRxmw\downloaded_packages
> library(haven)
read_sas(data_file, catalog_file = NULL, encoding = NULL,
catalog_encoding = encoding, cols_only = NULL)
write_sas(data, path)
3. How to read Weka Attribute-Relation File Format (ARFF) files in R? 
install.packages("foreign")
library(foreign)
Usage
read.arff(file)
Arguments
file	
a character string with the name of the ARFF file to read from, or a connection which will be opened if necessary, and if so closed at the end of the function call.

4. How to read a heavy csv/tsv file using readr package? 
> install.packages("readr")
> library(readr)
> # General function
read_delim(file, delim, col_names = TRUE)
# Read comma (",") separated values
read_csv(file, col_names = TRUE)
# Read semicolon (";") separated values
# (this is common in European countries)
read_csv2(file, col_names = TRUE)
    
# Read tab separated values
read_tsv(file, col_names = TRUE)

Assignment 2.2
1. Define matrix mymat by replicating the sequence 1:5 for 4 times and transforming into a matrix, sum 
over rows and columns
> a<-c(1:5)
> b<-c(1:5)
> c<-c(1:5)
> d<-c(1:5)
> mymat<-rbind(a,b,c,d)
> mymat
  [,1] [,2] [,3] [,4] [,5]
a    1    2    3    4    5
b    1    2    3    4    5
c    1    2    3    4    5
d    1    2    3    4    5
> colSums(mymat,na.rm = T,dims =1)
[1]  4  8 12 16 20
> rowSums(mymat,na.rm=T,dims=1)
 a  b  c  d 

15 15 15 15 


Assignment 2.3

For the above given data frames and tables perform the following operations:
 1. Return only the rows in which the left table have match 
2. Return all rows from both tables, join records from the left which have matching keys in the right table. 

install.packages("data.table")
library(data.table)
dt1 = as.data.table(df1)
dt2 = as.data.table(df2)
setkey(dt1, CustId)
setkey(dt2, CustId)
dt2[dt1, on = "CustId"]
merge(dt1, dt2, by = "CustId", all = TRUE)
merge(dt1, dt2)
merge(x = df1, y = df2, by = NULL)
> dt1 = as.data.table(df1)
> dt2 = as.data.table(df2)
> setkey(dt1, CustId)
> setkey(dt2, CustId)
> dt2[dt1, on = "CustId"]
   CustId State Product
1:      1  <NA>      TV
2:      2 Texas      TV
3:      3  <NA>      TV
4:      4 Texas   Radio
5:      5  <NA>   Radio
6:      6   NYC   Radio
> merge(dt1, dt2, by = "CustId", all = TRUE)
   CustId Product State
1:      1      TV  <NA>
2:      2      TV Texas
3:      3      TV  <NA>
4:      4   Radio Texas
5:      5   Radio  <NA>
6:      6   Radio   NYC
> merge(dt1, dt2)
   CustId Product State
1:      2      TV Texas
2:      4   Radio Texas
3:      6   Radio   NYC
> merge(x = df1, y = df2, by = NULL)
   CustId.x Product CustId.y State
1         1      TV        2 Texas
2         2      TV        2 Texas
3         3      TV        2 Texas
4         4   Radio        2 Texas
5         5   Radio        2 Texas
6         6   Radio        2 Texas
7         1      TV        4 Texas
8         2      TV        4 Texas
9         3      TV        4 Texas
10        4   Radio        4 Texas
11        5   Radio        4 Texas
12        6   Radio        4 Texas
13        1      TV        6   NYC
14        2      TV        6   NYC

Assignment 2.4 
1. x <- c(‘data.science.in.R’, ‘machine.learning.in.R’) 
Perform the below string Operation: • Replace the period character "." within each string with another character i.e. "-" minus sign.

x <- c("data.science.in.R","machine.learning.in.R") 
x
y<-gsub("[.]","-",x)
y
> x <- c("data.science.in.R","machine.learning.in.R") 
> x
[1] "data.science.in.R"     "machine.learning.in.R"
> y<-gsub("[.]","-",x)
> y
[1] "data-science-in-R"     "machine-learning-in-R"



 2. x <- c('data.science.in.R','machine.learning.in.R') 
Perform the below String Operation: • Append again with “-“ minus sign character at the start of the each string and finally concatenate all the 
string within the vector to form a final single string and assigning it the object. 

> x <- c("data.science.in.R","machine.learning.in.R") 
> x
[1] "data.science.in.R"     "machine.learning.in.R"
> y<-gsub("[.]","-",x)
> y
[1] "data-science-in-R"     "machine-learning-in-R"
> 
> paste(y,collapse = "-")
[1] "data-science-in-R-machine-learning-in-R"

Assignment 2.5
1. Get w and W States from USArrest Data Set



2. Count Character of each row and prepare Histogram
> foo <- function(df){ 
+ x <- as.character(df) 
+ sapply(strsplit(x, " "), function(s) sum(nchar(s))) 
+ } 
> foo(df$w1) 
 [1]  7  6  7  8 10  8 11  8  7  7  6  5  8  7  4  6  8  9  5  8 13  8  9 11  8  7  8
[28]  6 12  9  9  7 13 11  4  8  6 12 11 13 11  9  5  4  7  8 10 12  9  7
> Histvectors<-c(7,6, 7, 8, 10, 8,11, 8,7,7,6,5,8,7,4,6,8,9,5,8,13,8,9,11,8,7,8,6,12,9,9,7,13,11,4,8,6,12,11,13,11,9,5,4,7,8,10,12,9,7)
> library(ggplot2)
> hist(Histvectors)





