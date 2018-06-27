Assignment 1.2 
1.	What should be the output of the following Script?
v<-c (2,5.5,6)
t<-c (8,3,4)

Output
[1] 0 1 1

2.	You have 25 excel files with names as xx_1.xlsx, xx_2.xlsx, ........xx_25.xlsx in a dir.
Write a program to extract the contents of each excel sheet and make it one df.
# Install readxl  or openxlsx package in R..  install.packages()
# Name the files as XX_1……xx_25
getwd()
# get the location
setwd()
#  create a list of all files in the working directory with the .csv extension
files <- list.files(pattern="*.xlsx")
require(purrr)
mainDF <- files %>% map_dfr(read.xlsx)

3.	If the same files has .csv extension what would be the script? 
XX1<- read.xlsx ("D:/Baskaran_details1/data-01.csv")
XX2<- read.xlsx ("D:/ Baskaran_details2/data-02.csv")
XX3<- read.xlsx("D:/ Baskaran_details3/data-03.csv")
data_merged<-merge(data1,data2,all.x = TRUE, all.y = TRUE)
data_merged2<-merge(data_merged,data3,all.x = TRUE, all.y = TRUE)
Merged_Excel <-data.frame(“Merged.Excel”)