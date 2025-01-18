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
| Method          | When to use                                          |
|-----------------|------------------------------------------------------|
| Min Max Scaling | Data does not have normal distribution KNN algo      |
| Standardization | Data have normal distribution Linear regression algo |
