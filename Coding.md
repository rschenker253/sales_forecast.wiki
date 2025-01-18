#### Data Preprocessing
There are a few steps in it
- Identify which data are useful and not useful <br> 

I chose to combine calendar & inventory dataset with sales_train dataset <br>
Here are the columns that i will omit when combining.

| Columns                                               | Reason                                                  |
|-------------------------------------------------------|---------------------------------------------------------|
| L3_category_name_en - L4_category_name_en (inventory) | Main and L1 categories are enough to group the items   |
| warehouse (inventory & calendar)                      | Warehouse column alreadly exists in sales_train dataset |
| holiday_name (calendar)                               | Holiday name is not needed as there is date |

***Data Cleaning*** <br>
There are missing values in total_orders and sales column as below. <br>
As the percentage of missing values in total_orders column are 0.0013%, they are removed from the dataset  <br>

![dataframe_missing_values_50](https://github.com/user-attachments/assets/ba48e356-38ea-46be-a1d8-120fa75150a0)

***Normalize data*** <br>
Before deciding on the method, we must first check the data distribution <br>
Min Max Scaling is chosen as the data distribution is not evenly distributed. 

![histogram_40](https://github.com/user-attachments/assets/2a05c452-806b-498a-b172-e801cd096f95)

| Method          | When to use                                          |
|-----------------|------------------------------------------------------|
| Min Max Scaling | Data does not have normal distribution KNN algo      |
| Standardization | Data have normal distribution Linear regression algo |

***Encoding Categorical values*** <br>
One Hot Encoding is chosen as the categories do not have any order or pattern <br>

| Method           | When to use                                            |
|------------------|--------------------------------------------------------|
| One Hot Encoding | Suitable for nominal categories                        |
| Label Encoding   | Suitable for ordinal categories                        |
| Ordinal Encoding | Encodes ordinal categories based on a predefined order |

***Handling Outliers*** <br>
Interquartile Range is chosen as the data is not normally distributed  <br>
| Method              | When to use                                 |
|---------------------|---------------------------------------------|
| Z-Score             | Data with normal distribution               |
| Interquartile Range | Data with not normal distribution           |
| Isolation Forest    | Large datasets                              |

#### Exploratory Data Analysis
