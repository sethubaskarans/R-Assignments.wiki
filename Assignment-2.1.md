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