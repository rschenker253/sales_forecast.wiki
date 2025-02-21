#### Problem Statement
***What are we building?***<br>
- Develop a predictive model to predict sales of each selected warehouse inventory for next 14 days using historical sales data from Aug 2020-June 2024. <br>
- Build other products that can be useful for the team as well. <br>

***Why are we building this?***<br> 
- Accurate sales forecasts are crucial for planning process, supply chain processes, delivery logistics and inventory management. 
- Minimize waste and streamline operations, making our e-grocery services more sustainable and efficient.
- Enhance customer service and contribute to Rohlik mission of sustainable and efficient e-grocery delivery.

***Assumptions about the problem***<br> 
- Higher orders and sales during holidays and dicounts <br>
- Meat and Fish will have the highest order compared to other categories like bread and fruit & vegetable as it have the shortest shelf life <br>
- Certain items will be affected by holidays and winter season <br>

#### Business Model 
***What is the business about?***<br> 
Rohlik Group is an online grocery store in Europe.

***Purpose of Business Model Canvas***<br>
Able to explain the business model at one glance.

***9 Components of a Business Model Canvas***<br>
| Component              | Description                                              |
|------------------------|----------------------------------------------------------|
| Customer Segments      | Who are your target customers?                           |
| Value Propositions     | What value do you provide to your customers?             |
| Channels               | How do you let your customers know your value?           |
| Customer Relationships | How do we retain, grow our customer base?                |
| Revenue Streams        | How does the business earn money?                        |
| Key Resources          | What are the resources to make your business model work? |
| Key Activities         | Most important tasks to provide value to customers       |
| Key Partnerships       | Key Partners? Key Suppliers?                             |
| Cost Structure         | Major costs incurred to operate the business             |

***Rohlik Business Model Canvas***<br>
![business_model_canvas_done_50](https://github.com/user-attachments/assets/75c7500d-1286-430e-9d34-94972649998a)

#### User Stories
***Purpose of user stories?***<br> 
It is to articulate how a software feature will provide value to the customer. <br>
After reading a user story, the team knows why they are building, what they're building, and what value it creates.
<br><br>
***How to write user stories?***<br> 
As a (role), i want (goal), so that (reason) <br>
Role: User of the product. <br>
Goal: What do they want from the product. <br> 
Reason: Why the user wants it. <br>
1. As a warehouse manager, i want to know when there will be high orders so that i can allocate more staff to the specific warehouse to handle the orders.<br>
***End User Goal***
- To minimize order processing delays and to ensure order is delivered on time. <br>
***End Business Goal***<br>
- Improve order processing efficiency and reduce delivery times <br>
- Enhance customer satisfaction by ensuring timely order fulfillment <br>
***Acceptance Criteria***<br>
- Model should provide accurate forecasts of order volume for each warehouse and take seasonal events/holidays in account. <br><br>
2. As a inventory manager, i want to know which items will have high/low demand so that i can increase/reduce inventory from supplier. <br>
***End User Goal***
- To optimize inventory levels, minimizing stockouts and reducing excess inventory. <br>
- Sufficient inventory of high-demand items while minimizing costs associated with holding excess inventory. <br>
***End Business Goal***<br>
- Improve inventory turnover. <br>
- Minimize stockouts and lost sales opportunities. <br>
***Acceptance Criteria***<br>
- Model should provide accurate forecasts of demand for individual products. <br><br>
3. As a customer service manager, i want to know when there will be high orders so that i can allocate more staff to answer customer queries.<br>
***End User Goal***
- Ensure there are sufficient staff to handle customer enquries during high order volume period. <br>
***End Business Goal***<br>
- Improve customer service response times and reduce customer dissatisfaction. <br>
***Acceptance Criteria***<br>
- The system should provide accurate forecasts of customer support ticket volume. <br><br>
4. As a finance manager, i want to know whether seasonal events will contribute to higher sales so that i can increase/reduce budget for marketing campaigns.<br>
***End User Goal***
- To optimize marketing spend by aligning campaigns with periods of high demand. <br>
***End Business Goal***<br>
- Maximize sales during peak seasons. <br>
***Acceptance Criteria***<br>
- Model should identify and analyze the impact of seasonal events on sales. <br>
5. As a business intelligence analyst, i want to view a dashboard that allows me to draw insights and patterns from historical sales data.<br>
***End User Goal***
- Better understanding of sales trends and patterns. <br>
***End Business Goal***<br>
- Improve data-driven decision-making. <br>
***Acceptance Criteria***<br>
- Dashboard should be easy to use and understand. <br>
- Dashboard should consist of key sales metrics. <br>
- Dashboard should be updated regularly with the latest sales data. <br>

#### Release Plan
***Scopeboxed or Timeboxed plan?***<br> 
Timeboxed plan will be more suitable as i'm not sure what other products can be developed besides a predictive model and working within a deadline makes the project more efficient.

Release Goal: Build a predictive model by 24 Jan 2025 and build other products by 31 Jan 2025. <br>
Release Timeline: 1 week (Predictive Model). 2 weeks (Others) <br>

| Task                      | Estimated Date | Status |
|---------------------------|----------------|--------|
| User Stories              | 17 Jan         | Done   |
| Release Plan              | 17 Jan         | Done   |
| Kanban board              | 17 Jan         | Done   |
| Business Model Canvas     | 17 Jan         | Done   |
| Version Control Setup     | 17 Jan         | Done   |
| Testing                   | -              |        |
| CI/CD with Github Actions | -              |        |
| Refactoring               | -              |        |
| Documentation             | -              |        |
| Data Pipeline             | Optional       |        |
| Data Preprocessing        | 18 Jan         | Todo   |
| EDA Analysis              | ?? Jan         |        |
| Model Selection           | ?? Jan         |        |
| Evaluate Model            | ?? Jan         |        |
| Dashboard                 | ?? Jan         |        |
| Retail Sector Analysis    | ?? Jan         |        |
| Financial Modeling        | ?? Jan         |        |
| Chatbot                   | ?? Jan         |        |

#### Computer Architecture
***3 Tier Architecture***<br> 
![computer_architecture(3)](https://github.com/user-attachments/assets/a48b2920-aecf-452b-be54-a33eb0c20d54)

***How does it work?***<br> 
- Placeholder 

#### Database 
##### Conceptual Data Model 
***Entities***<br> 
- Users, Items , Holidays , Warehouse

***Attributes***

| Users            	| Items            	| Holidays               	| Warehouse                 
|------------------	|------------------	|------------------------	| ------------------------	
| Delivery address 	| Availability     	| Date                   	| Purchase Date                        
| Email address    	| Category         	| Holiday name           	| Purchase price              
| Membership       	| Date             	| Holiday                	| Item                        
| Password         	| Discount type    	| Shops closed           	| Item quantity                 
| Payment details       | Item             	| School holidays        	| Item unique id               
| Name                 	| Item quantity    	| Winter school holidays 	| Unique id                             
|                  	| Item description 	|                        	| Expiry date                             
|                  	| Item unique id   	|                        	|                               
|                  	| Total orders     	|                        	|                               
|                  	| Sales            	|                        	|                               
|                  	| Unique id        	|                        	|                               
|                  	| Warehouse        	|                        	|                               

***Relationships***<br> 
- Many to Many Relationship
- User can purchase more than one item and Items can be bought from one or more users 
- One or more items can be on promotion during holidays
- One or more items can be stored in one or more warehouses

***Diagram***<br> 
![conceptual_data_model(1)](https://github.com/user-attachments/assets/a343d877-35f6-4045-ab99-2b853614ee58)

##### Logical Data Model
***Diagram***<br> 
![data_model(1)](https://github.com/user-attachments/assets/20faea3e-28db-4664-8089-3a76ae7909b0)

##### Physical Data Model
***Diagram***<br> 
- Placeholder