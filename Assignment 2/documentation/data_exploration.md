# Part 1
## Step 0: Complete Lab 2 First
lab2_dataflow_complete.png

## Step 1: Download Kaggle Dataset
Download the files below from: [kaggle]([https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data])
- train.csv
- stores.csv
- oil.csv

## Step 2: Upload to Cloud Storage
cloud_storage_files.png

## Step 3: Explore the Data

**How many stores are in the dataset?**

Stores_nbr column in the stores.csv identifies the stores in our dataset.

`-- Identify how many stores we have in our csv data
SELECT  COUNT(DISTINCT  type)
FROM mgmt590-lab2-project.assignment2_dataset.stores-pipeline-table`;`

ANSWER: 54
```
-- Identify how many stores we have in each type of store
SELECT	type,
	COUNT(store_nbr) AS number_of_stores
FROM `mgmt590-lab2-project.assignment2_dataset.stores-pipeline-table`
`GROUP BY	type
ORDER BY number_of_stores DESC;
```
ANSWER: There is a total of 54 stores categorized in 5 different types

Row  type  number_of_stores
1  D  18
2  C  15
3  A  9
4  B  8
5  E  4

**What date range does it cover?**
```
-- Identify the date range
SELECT  MIN(date)  AS  start_date, MAX(date)  AS  end_date
FROM  `mgmt590-lab2-project.assignment2_dataset.train-pipeline-table`;`
```
ANSWER:

Start_date: 2013-01-01
End_date: 2017-08-15

**What are the product families?**
```
-- Identify the product families
SELECT  DISTINCT  family
FROM  `mgmt590-lab2-project.assignment2_dataset.train-pipeline-table`;
```

ANSWER: There are 33 product families

Row  family
1  AUTOMOTIVE
2  BABY CARE
3  BEAUTY
4  BEVERAGES
5  BOOKS
6  BREAD/BAKERY
7  CELEBRATION
8  CLEANING
9  DAIRY
10  DELI
11  EGGS
12  FROZEN FOODS
13  GROCERY I
14  GROCERY II
15  HARDWARE
16  HOME AND KITCHEN I
17  HOME AND KITCHEN II
18  HOME APPLIANCES
19  HOME CARE
20  LADIESWEAR
21  LAWN AND GARDEN
22  LINGERIE
23  LIQUOR,WINE,BEER
24  MAGAZINES
25  MEATS
26  PERSONAL CARE
27  PET SUPPLIES
28  PLAYERS AND ELECTRONICS
29  POULTRY
30  PREPARED FOODS
31  PRODUCE
32  SCHOOL AND OFFICE SUPPLIES
33  SEAFOOD

