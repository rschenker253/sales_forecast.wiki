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

***Which features are useful?*** <br>
| Columns           | Useful? |
|-------------------|---------|
| unique_id         | No as it is just a unique id for inventory         |
| date              | Yes as the day can affect the sales volume (holiday/weekend)        |
| warehouse         | ?        |
| total_orders      | Yes as this is one of the main features used for prediction  |
| sales             | Yes as this will be the target variable used for prediction        |
| sell_price_main   | Yesas this is one of the main features used for prediction        |
| availability      | ?        |
| type_0_discount   | Yes as discounts may affect sales        |
| type_1_discount   | Yes as discounts may affect sales         |
| type_2_discount   | Yes as discounts may affect sales         |
| type_3_discount   | Yes as discounts may affect sales         |
| type_4_discount   | Yes as discounts may affect sales         |
| type_5_discount   | Yes as discounts may affect sales         |
| type_6_discount   | Yes as discounts may affect sales         |
| product_unique_id | No as it is just a unique id for inventory        |
| name              | Yes as sales volume can be affected due to seasons        |
| L1_category_name_en| ?         |
| L2_category_name_en| ?         |
| holiday            | Yes as sales volume can be affected due to seasons         |
| shops_closed       | Yes as sales volume can be affected due to seasons         |
| winter_school_holidays|Yes as sales volume can be affected due to seasons         |
| solution_id        | No as it is just a unique id         |
| month              | ?        |
| year               | ?         |
| sales_total        | No as this is not necessary  |

***Simple Random Sampling of data*** <br>
I have used a sample of 10% <br>
Sampling of the data is necessary as it will help to reduce the memory used and resolve the error below when trying to encode categorical features

![memory_error](https://github.com/user-attachments/assets/7aa045aa-4c1d-44ca-ae5a-a4d8a661aa44)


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
- Total orders over the years (2021-2023) <br>
It have increased 30.5% in 2022 and 18.3% in 2023  <br>

![total_orders_year_matplotlib](https://github.com/user-attachments/assets/c186faeb-9f3e-4d54-a6ff-283a27672d3d)

- Total orders by months (2021-2023) <br>
Dec, Nov, Oct have the most number of order as compared to the rest of the months <br>

![total_orders_month_matplotlib](https://github.com/user-attachments/assets/2d586666-ed8f-4dde-974d-480a5f61cf98)


#### Model Selection
***Time Series Model (Simple Moving Average)*** <br>
Placeholder

***Time Series Model (Exponential Smoothing)*** <br>
Placeholder

***Time Series Model (ARIMA)*** <br>
Placeholder

***Time Series Model (SARIMA)*** <br>
Placeholder

***Linear Regression Model*** <br>
Placeholder

***Decision Trees*** <br>
Placeholder

***Random Forests*** <br>
Placeholder

***Gradient Boosting Machines*** <br>
Placeholder

***Neural Networks*** <br>
Placeholder

***Support Vector Machines*** <br>
Placeholder

***Vector Autoregression*** <br>
Placeholder

***Error Correction Models*** <br>
Placeholder
