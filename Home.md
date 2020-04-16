# ICP 10 (DataFrames & SQL in Pyspark)
## Introduction
In this ICP, we worked with Spark DataFrame and spark sql. Spark DataFrames are recent addition to Spark and provides very important features. It has the ability to scale, supports wide array of data formats & storage systems, and provides APIs for Python, Java, Scala and R. 

### Input
Part 1
* Importing the dataset and creating DataFrame
 ![](https://github.com/paul-gmz/BDP-ICP10/blob/master/Documentation/1.PNG)
* Saving the data to a file
![](https://github.com/paul-gmz/BDP-ICP10/blob/master/Documentation/8.PNG)
* Dropping duplicate data
![](https://github.com/paul-gmz/BDP-ICP10/blob/master/Documentation/2.PNG)
* Creating two temp tables (TechCompany & NonTechCompany) and performing an Union between them
![](https://github.com/paul-gmz/BDP-ICP10/blob/master/Documentation/3.PNG)
* Performing on group by on Treatment col and using count aggregate function
![](https://github.com/paul-gmz/BDP-ICP10/blob/master/Documentation/4.PNG)

Part 2
* Performing a left join on Gender between TechCompany and NonTechCompany
![](https://github.com/paul-gmz/BDP-ICP10/blob/master/Documentation/5.PNG)
* Performing a group by on country and counting the occurrence and ordering in descending order
![](https://github.com/paul-gmz/BDP-ICP10/blob/master/Documentation/6.PNG) 
* Fetching the 13th row
![](https://github.com/paul-gmz/BDP-ICP10/blob/master/Documentation/7.PNG)
### Output
Part 1
* Data written to a file
![](https://github.com/paul-gmz/BDP-ICP10/blob/master/Documentation/out1.PNG)
* Query Results:
![](https://github.com/paul-gmz/BDP-ICP10/blob/master/Documentation/out3.PNG)
![](https://github.com/paul-gmz/BDP-ICP10/blob/master/Documentation/out4.PNG)
Part 2
* Query results:
![](https://github.com/paul-gmz/BDP-ICP10/blob/master/Documentation/out5.PNG)
![](https://github.com/paul-gmz/BDP-ICP10/blob/master/Documentation/out6.PNG)
![](https://github.com/paul-gmz/BDP-ICP10/blob/master/Documentation/out7.PNG)

## Limitation/Issues
## References 
https://spark.apache.org/docs/latest/api/python/index.html
