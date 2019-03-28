
In this blog post, we are going to compare graphing methods in R and Tablaeu.

# Introduction
For the dataset, we are going to use the Boston crime data (2016 - 2018) from Kaggle.

[Here is the link for the data](https://www.kaggle.com/ankkur13/boston-crime-data)

The data consists 2,60,760 rows and 17 columns. Each row represents individual incident. 
Here are types of features in columns: 
INCIDENT_NUMBER, OFFENSE_CODE, OFFENSE_CODE_GROUP, OFFENSE_DESCRIPTION, DISTRICT, REPORTING_AREA, SHOOTING, OCCURRED_ON_DATE, YEAR, MONTH, DAY_OF_WEEK, HOUR, UCR_PART, STREET, LATITUDE, LONGITUDE, LOCATION.

# Using R
First, we will try plotting different graphs using R.


```{r}
crime <- read.csv("~/Downloads/crime.csv")
```

### Drawing a stacked bar chart 
```{r}
library(ggplot2)
ggplot(data = crime, aes(x=HOUR, fill = OFFENSE_CODE_GROUP)) +
  geom_histogram(bins = 24, position="stack") +
  scale_fill_discrete(guide=FALSE)
```
![bar chart](file:///Users/donghyunlee/Desktop/bar.png)
![aabb](https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/d135f39a-7d15-458c-a58d-cc35e304f9d4/9-stacked-bar-chart-final-large-opt.png)

### Drawing a map using leaflet

### Drawing a timeseries 

# Using Tableau

Introduction
Example using A
Example using B
Comparison of A and B
Questions to consider:

Big picture: do A & B do the same thing or complement each other? Was one designed to replace the other? Is one better suited for certain types of tasks?
Do their features differ? If so, how?
How does the quality of documentation compare?
Are both in active development?
Do you experience any problems with either?
Do the learning curves differ?
What are pros and cons of each?