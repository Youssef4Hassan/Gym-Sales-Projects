# Product's supplement Sales Analysis



## Problem Statement

This data analysis project aims to provide insight into sales performance Product's supplement over past years.by analyzing data determine problems: product returns and their impact on net sales. Through data analysis, we aimed to identify the  some products had higher return rates because they were purchased more frequently by certain customer segments than others, We also identified differences in the regions where these products were sold we can adjust customer and geographic targeting through marketing strategy to reduce returns and increase sales.,customers were purchasing less frequently, while most purchases came from new customers. By changing the marketing strategy, we managed to attract more customers and retain existing ones, encouraging them to purchase again. Currently, we are working on reducing customer loss through more accurate marketing targeting


## Steps followed 

#### Data Extracting
 Load data into Power BI Desktop From dataset is a Excel file.
 
![Step 1](https://github.com/user-attachments/assets/9641c878-31f5-4f14-8ad2-7cd320a72954)

#### Data Preparation and Cleaning

- Step 1 : Open power query editor & in view tab under Data preview section, check "column distribution", "column quality" & "column profile" options.
- Step 2 : Also Check Data quality by use Captlize Each Word & Trim, detect Data type".
- 
  <img width="1920" height="1020" alt="Clean Data" src="https://github.com/user-attachments/assets/9f0cc0cb-dbab-482d-8064-24a5476cf861" />



- Step 3 : Merge Queries to denormalized data & make Relocated in Fact table".

  <img width="1920" height="1025" alt="Mearge query (Data preparation)" src="https://github.com/user-attachments/assets/f4d5c022-aa95-44e1-9481-d1e6c8b40ae0" />


#### Load Data and create data model

 load data into data model make star schema model to help us in calculation")

![Load Data](https://github.com/user-attachments/assets/e4b7a6ce-0c4d-4efc-b1dd-0947e8563b84)

![Data Model](https://github.com/user-attachments/assets/d1fd614a-a3f0-4989-a50e-3b7d4dc2a9c1)

#### Data Analysis

###### Revenue Measures
Revenue Over time
Revenue By Country Name 
Revenue By Category 
Revenue By Business Type

![Caluclation by DAX](https://github.com/user-attachments/assets/bbbd1e0b-3240-4b87-8198-ab18da415ae4)

###### Customres Measures
#customers By month
#customers By Business Type
#customers By Continent
distinguishing between new and returning customers in both sales and orders

<img width="1182" height="238" alt="Screenshot 2026-12-07 181840" src="https://github.com/user-attachments/assets/b60bb279-4dfb-442c-9070-6145ea2b0b22" />


###### Return Measures

Order & Customer return by subcategory
Order & Customer return by month
Order & Customer return by Region

<img width="1382" height="103" alt="Screenshot 2026-12-07 182039" src="https://github.com/user-attachments/assets/fa83d908-b3ab-4e4f-8394-1353e19031e7" />

#### Data Visualize

- ###### Revenue Dashboard 
Create Four Card (Revenue,Profit,cost,Quantity)
insights
Revenue Over time
Revenue By Country Name 
Revenue By Category 
Revenue By Business Type

Determine Most Sales Over Time
Determine Most Sales Country Name
Determine Most Sales Category
Determine Most Sales Business Type



![Revenue Dashboard](https://github.com/user-attachments/assets/5aba1960-e598-4b47-992c-1a83bd92de29)
. 
- ###### Visual filters (Slicers)
- were added for Two fields named "Year", "Continent", creat arrow trend to provide change year-over-year.

  Determine Are We increase or decrease over years

![year-over-year](https://github.com/user-attachments/assets/578feaa1-5729-4335-8716-e3d4082bb200)

- ###### Root Cause analysis
- for Category to Know More detailed to each category & summary aim to more details about each product and know most product sales, most product return
- 
  <img width="1224" height="674" alt="product analysis" src="https://github.com/user-attachments/assets/1c5697a9-553b-445c-af16-72bb241efc5f" />

<img width="1472" height="936" alt="Screenshot 2026-12-07 182425" src="https://github.com/user-attachments/assets/9a75826e-2786-49de-8d35-b04ce79f2a48" />

Create Root Cause analysis for Demographic to Know More detailed to Region which can determine most region sales 
and return

<img width="1660" height="807" alt="Screenshot 2026-12-07 182329" src="https://github.com/user-attachments/assets/b5b9ae11-cdff-4861-a5b6-e094988730e8" />

        
- ###### Customer analysis Dashboard 
Create Four Card (Revenue,#customers,#Ordes,Quantity)
insights
Churn analysis (to know are we gain customer or lose )
orders frequency (to know are customer take order more than one time )
#customers By month
#customers By Business Type
#customers By Continent
distinguishing between new and returning customers in both sales and orders
to know are customers 

![Customer analysis Dashboard](https://github.com/user-attachments/assets/cc4ff429-2f4a-49b5-9dd5-b8624e28980a)


![Customer details](https://github.com/user-attachments/assets/de390c96-d770-4349-ad0f-06133a43ba12)

- Visual filters (Slicers) were added for Two fields named "Year", "Country Name", creat arrow trend to provide change year-over-year..

- ###### Return analysis Dashboard
Create Four Card (Revenue return,#customers return,#Ordes return,Quantity return)
insights
Order & Customer return by subcategory
Order & Customer return by month
Order & Customer return by Region

Determine Most Sales Over Time
Determine Most Sales sub_Category
Determine Most Sales Region


distinguishing between Oreder and customer returning customers By bookmarks 

![return analysis by orders](https://github.com/user-attachments/assets/863b8a7a-2c63-4928-b7a8-a52168e58872)

![return analysis by customer](https://github.com/user-attachments/assets/1974e68f-66f3-47a6-8999-4542728a5d1f)
