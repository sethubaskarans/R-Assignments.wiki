1.	Read multiple JSON files into a directory to convert into a dataset.
# Install rjson Package. In the R console, you can issue the following command to install the rjson package. 
install.packages("rjson")
Input Data. Create a JSON file by copying the below data into a text editor like notepad. ...
{ 
   "ID":["E1","E2","E3","E4","E5","E6","E7","E8" ],
   "Name":["NAME1","NAME2","NAME3","NAME4","NAME5","NAME6","NAME7","NAME8" ],
   "Salary":["6213.3","5115.2","6111","7229","8433.25","5378","6332.8","7221.5" ],
   
   "StartDate":[ "1/1/2012","9/23/2013","11/15/2014","5/11/2014","3/27/2015","5/21/2013",
      "7/30/2013","6/17/2014"],
   "Dept":[ "IT","Operations","IT","HR","Finance","IT","Operations","Finance"]
}
Read the JSON File. The JSON file is read by R using the function from JSON(). ...
Convert JSON to a Data Frame
> RESULT=fromJSON(file="JSON TXT.JSON")
> print(RESULT)
$`ID`
[1] "E1" "E2" "E3" "E4" "E5" "E6" "E7" "E8"

$Name
[1] "NAME1" "NAME2" "NAME3" "NAME4" "NAME5" "NAME6" "NAME7" "NAME8"

$Salary
[1] "6213.3"  "5115.2"  "6111"    "7229"    "8433.25" "5378"    "6332.8"  "7221.5" 

$StartDate
[1] "1/1/2012"   "9/23/2013"  "11/15/2014" "5/11/2014"  "3/27/2015"  "5/21/2013" 
[7] "7/30/2013"  "6/17/2014" 

$Dept
[1] "IT"         "Operations" "IT"         "HR"         "Finance"    "IT"        
[7] "Operations" "Finance"   


2.	Parse the following JSON into a data frame.
Parse returns the parsed but unevaluated expressions in a list.
> js<-'{
+ "name":null"release_date_local":null,"title":"3(2011),
+ "opening_weekend_take":1234,"year":2011,
+ "release_date_wide":"2011-09-16","gross":59954
+ }'
> print(js)
[1] "{\n\"name\":null\"release_date_local\":null,\"title\":\"3(2011),\n\"opening_weekend_take\":1234,\"year\":2011,\n\"release_date_wide\":\"2011-09-16\",\"gross\":59954\n}"

> 



3.	Write a script for Variable Binning using R.

> dataset <- c(4,7,9,1,10,15,18,19,3,16,10,16,12,22,2,23,16,17)
> data.frame(dataset, bin=cut(dataset, c(1,4,9,17,23), include.lowest=TRUE))
   dataset     bin
1        4   [1,4]
2        7   (4,9]
3        9   (4,9]
4        1   [1,4]
5       10  (9,17]
6       15  (9,17]
7       18 (17,23]
8       19 (17,23]
9        3   [1,4]
10      16  (9,17]
11      10  (9,17]
12      16  (9,17]
13      12  (9,17]
14      22 (17,23]
15       2   [1,4]
16      23 (17,23]
17      16  (9,17]
18      17  (9,17]