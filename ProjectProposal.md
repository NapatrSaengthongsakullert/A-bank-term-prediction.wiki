# A Bank Term Deposit Prediction
My project is used to find the relationship between people in the data table for bank managers to predict who has an interest percentage in bank campaigns.

Term deposits are a liability source of income for a bank. A term deposit is a cash investment held at a financial institution. Your money is invested for an agreed rate of interest over a fixed amount of time, or term. The bank has various outreach plans to sell term deposits to their customers such as email marketing, advertisements, telephonic marketing, and digital marketing.
Telephonic marketing campaigns remain one of the most effective ways to reach out to bank clients because they allow for direct and personal interaction with clients. It provides an opportunity for banks to establish a rapport with clients and address their specific needs and concerns. However, they require huge investments as large call centers are hired to execute these campaigns. Hence, it is crucial to identify the customers most likely to convert beforehand so that they can be specifically targeted via call.
The data is related to direct marketing campaigns (phone calls) of a Portuguese banking institution. The classification goal is to predict if the client will subscribe to a term deposit (variable y).

### Main Features
* See the graph for request columns
* See related information from each client
* Customize your graph design
* Update data table for new clients or remove old clients

### Data Used
My data is related to the marketing campaigns of a Portuguese banking institution for bank managers to predict if the client will subscribe to a term deposit, I will use test.csv file to do this in my project but this file doesn’t have a variable “name” I just want to put it by myself for the work I want to do with

Source: [Banking-Dataset-Marketing-Target](https://www.kaggle.com/datasets/prakharrathi25/banking-dataset-marketing-targets)

This is the data dictionary:
| Variable        | Type           | Description  |
| ------------- |:-------------:| -----:|
| 1. client’s id      | numerical | Numeric identifiers for all clients to identify everyone |
| 2. age      | numerical | Age of person |
| 3. job      | categorical      |   Type of job (admin, unknown, unemployed, management, housemaid, entrepreneur, student) |
| 4. marital | categorical     |    Marital status (married, divorced, single) |
| 5. education      | right-aligned | Education of person (unknown, secondary, primary, tertiary) |
| 6. default      | categorical      |   Has credit in default? (yes,no) |
| 7. balance | numerical      |    Average yearly balance |
| 8. housing      | categorical | Has a housing loan? (yes,no) |
| 9. loan      | categorical      |   Has a personal loan? (yes,no) |
| 10. contact | categorical      |    Contact communication type (unknown, telephone, cellular) |
| 11. day      | numerical | Last contact day of the month |
| 12. month      | categorical      |   Last contact month of the year(Jan, Feb,...,Dec) |
| 13. duration | numerical      |    Last contact duration  |
| 14. campaign      | numerical | Number of contacts performed during this campaign and for this client |
| 15. pdays      | numerical      |   Number of days that passed by after the client was last contacted from a previous campaign  |
| 16. previous | numerical      |    Number of contacts performed before |
| 17. poutcome      | categorical | The outcome of the precious marketing campaign (unknown, other, failure, success) |
| 18. y      | categorical      |   Has the client subscribed to a term deposit(yes, no) |

I want to show age, balance, poutcome as a histogram graph because I want to sort them and take advantage of min, max while education, default, housing, loan as a pie graph. After all, a pie graph is easy to see and understand. All variables in pie graph I do not want to sort or take advantage of min and max. 
