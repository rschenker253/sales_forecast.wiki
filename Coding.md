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
| sell_price_main   | Yes as this is one of the main features used for prediction        |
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

#### Exploratory Data Analysis
***Check Correlations between numeric columns*** <br> 
Product id and unique id, shops_closed and holidays have high-correlation with one another 

![Figure_1](https://github.com/user-attachments/assets/4c72187b-8e65-4e1c-a174-8923b4056107)

***Check Correlations with target variable only***  <br> 
None of the numeric columns have high-correlation with the target variable (sales) 

![Screenshot 2025-02-06 151148](https://github.com/user-attachments/assets/360934a5-5a3c-4ee3-8a18-5cffa60c9551)

***Univariate plot (Box and Whisker Plot)*** <br>
Placeholder 

![box_whisker](https://github.com/user-attachments/assets/79d08fb9-7385-4576-8098-d6fae5cde7cf)

***Univariate plot (Histogram)*** <br>
Placeholder 

![histogram](https://github.com/user-attachments/assets/7dde5e98-5274-4b7a-b542-0831ebd2cf1b)

***Total Sales Percentage by Warehouse*** <br>
Placeholder

![warehouse_sales](https://github.com/user-attachments/assets/786c8191-7dc8-46cf-929d-84a86b979d4b)


***Sales Trend by over time*** <br>
Placeholder

![sales](https://github.com/user-attachments/assets/601d628e-a484-4133-bce1-3aa22637bc15)


***Sales Trend by Warehouse*** <br>
Placeholder

![bruno_1](https://github.com/user-attachments/assets/35e0ab2a-156d-4b01-a982-1ee128e9f821)

![budapest_1](https://github.com/user-attachments/assets/a2abc4f1-af6a-4aea-bb2d-8548053a3a48)

![frankfurt_1](https://github.com/user-attachments/assets/a72985b9-2984-41c1-99fb-2dc39b62742f)

![munich_1](https://github.com/user-attachments/assets/2a5b9b2c-a484-4e0a-9526-af52389aa1b4)

![prague_1](https://github.com/user-attachments/assets/9a478759-a36b-4d2c-aa40-4c37f222bd1a)

![prague_2](https://github.com/user-attachments/assets/628d0029-436b-4399-b600-e6cf64cb1e55)

![prague_3](https://github.com/user-attachments/assets/e2f07ac8-5b19-4861-a699-887d148d3a44)

***Sales & Total Orders by Year/Month/Day*** <br>
Placeholder

![total_year](https://github.com/user-attachments/assets/0b985491-000d-47e1-bbe4-2bc2f4f1647f)

![total_month](https://github.com/user-attachments/assets/5dcbbf05-1093-49c4-83da-64c3061a8307)

![total_day](https://github.com/user-attachments/assets/1ce7b9a2-0be2-451b-8162-6dd85d8ed464)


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

***Correlation Matrix*** <br>
![correlation_matrix_30](https://github.com/user-attachments/assets/e50b63aa-850b-451d-ac3a-4c3e282e439b)

It shows that holidays and shop_closed columns are highly co-related with a value of 0.78.

Although these two features are highly-correlated but both features are needed as the model needs to analyze in the event of a holiday but the shops are still open, does this scenario affect sales?  

***Check Skew Distribution in dataset*** <br>

![skew_data](https://github.com/user-attachments/assets/db2b428f-8cd4-4a25-adcf-231927e31a49)

Although 88% of the columns are skewed, i choose to remain it as it is due to 2 reasons, we will not be using regression type models as it is not co-related and the skewness observed in the column are natural

#### Exploratory Data Analysis

- Total orders over the years (2021-2023) <br>
It have increased 30.5% in 2022 and 18.3% in 2023  <br>

![total_orders_year_matplotlib](https://github.com/user-attachments/assets/c186faeb-9f3e-4d54-a6ff-283a27672d3d)

- Total orders by months (2021-2023) <br>
Dec, Nov, Oct have the most number of order as compared to the rest of the months <br>

![total_orders_month_matplotlib](https://github.com/user-attachments/assets/2d586666-ed8f-4dde-974d-480a5f61cf98)


#### Model Selection for time-series forecasting
***Stats Model (Naive Forecasting)*** <br>
Naive Item Forecasting predicts the sales of each item for next x days based on the last observed sales  <br>
As the last observed date is 2 June 24, the next 14 days sales for each item will be the same as sales in 2 June 24 <br>
This method is not suitable as it assumes that sales will be constant and does not take seasonality (holidays) into account  <br>

***Stats Model (Simple Moving Average)*** <br>
Simple moving average takes the average of sales by number of periods <br> 
This method is not suitable as it does not take seasonality (holidays) into account  <br>

***Stats Model (Simple Exponential Smoothing)*** <br>
This method is not suitable as it does not take seasonality (holidays) into account  <br>
![ses](https://github.com/user-attachments/assets/65fbc29f-97fe-4c39-981f-1e34e1e66246)

***Stats Model (Holt-Winters Seasonal Method)*** <br>
Holt-Winters Seasonal model ??? <br>
This method is ?? <br>
![holt_seasonal_forecast](https://github.com/user-attachments/assets/6991fb65-4541-46aa-9671-72582d4e53b0)

***Model (Prophet)*** <br>
Prophet models model is designed to handle data that exhibits seasonal patterns <br>
This method is chosen as it is fast and able to predict short-term and long-term <br>
![prophet_sales](https://github.com/user-attachments/assets/3e7430b9-6993-4453-afb9-aa8acd06c197)

#### Regression Metrics 
Evaluation is not possible as we do not have the actual values to compare the accuracy of the model <br>

#### Cross Validation 


