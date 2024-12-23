The project aims to develop a predictive model and other useful products for the [Rohlik Sales Forecasting Challenge](https://www.kaggle.com/competitions/rohlik-sales-forecasting-challenge-v2/overview). It aims to adopt xtreme programming methodology. 

***Problem Statement*** <br>
Rohlik Group, a leading European e-grocery innovator, is revolutionizing the food retail industry. We operate across 11 warehouses in Czech Republic, Germany, Austria, Hungary, and Romania. 
This challenge focuses on predicting the sales of each selected warehouse inventory for next 14 days using historical sales data.

***Evaluation*** <br>
Submissions are evaluated on Weighted Mean Absolute Error (WMAE) between the predicted sales and the actual sales. Weights for the test evaluation can be found in the Data section.

***Submission file*** <br>
For each ID in the test set, you must predict a probability for the TARGET variable. <br> 
The file should contain a header and have the following format:
| id              | sales_hat |
|-----------------|-----------|
| 840_2024-06-10  | 12.01     |
| 2317_2024-06-15 | 13.32     |
| 738_2024-06-10  | 14.12     |
| 3894_2024-06-11 | 3.03      |
| 3393_2024-06-08 | 53.03     |