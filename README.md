# Smart Sales Analytics Dashboard

## Project Overview
The **Smart Sales Analytics Dashboard** is a complete end-to-end ETL and analytics project designed to collect, process, and visualize sales data from multiple sources. It demonstrates the workflow of a modern data pipeline, including data ingestion, cleaning, transformation, storage, and visualization for actionable insights.

This project is ideal for showcasing **SQL, ETL, data analysis, and dashboard visualization skills**.

---

## Features

- **Data Collection:** Supports multiple CSV files as input.
- **ETL Pipeline:** Cleans, transforms, and consolidates data into a single dataset.
- **Database Storage:** Uses SQLite (can be extended to MySQL or Redshift).
- **Analytics:** Generates metrics such as:
  - Daily sales trends
  - Top products by revenue
  - Customer segmentation
- **Visualization:** Interactive and insightful charts using Python libraries like Matplotlib and Seaborn.

---

## Dataset

The project uses a synthetic sales dataset (`sales_data_large.csv`) with the following columns:

| Column Name      | Description                          |
|-----------------|--------------------------------------|
| sale_id         | Unique ID for each sale               |
| customer_id     | Unique ID for each customer           |
| customer_name   | Customer full name                    |
| email           | Customer email                        |
| product_id      | Unique ID for each product            |
| product_name    | Name of the product                   |
| category        | Product category (Electronics, Furniture, etc.) |
| price           | Price per unit                        |
| quantity        | Quantity sold                         |
| total_amount    | Total price for the sale (price × quantity) |
| sale_date       | Date of the sale                      |

A large synthetic dataset is generated with Python using the `Faker` library.

---

## Tech Stack

- **Python:** Data processing and ETL pipeline
- **Pandas & NumPy:** Data manipulation
- **SQLite:** Local database for storing consolidated sales data
- **Matplotlib & Seaborn:** Data visualization
- **Git & GitHub:** Version control and project repository

---

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/Nazeya86/SmartSalesDashboard.git
cd SmartSalesDashboard
```

2.Install required Python packages:

pip install pandas numpy faker matplotlib seaborn

3.Generate a large synthetic dataset:

python generate_large_csv.py

4.Run the ETL and analytics notebook:

sales_analytics_pipeline.ipynb

5.Visualize the insights using charts for sales trends, top products, and customer segmentation.


<img width="1274" height="187" alt="image" src="https://github.com/user-attachments/assets/d58002de-0e5d-4899-917f-9cbc616c8d33" />
<img width="1431" height="187" alt="image" src="https://github.com/user-attachments/assets/5a391a8b-e37f-4f50-8e65-d41d0f89d67c" />
<img width="1012" height="599" alt="image" src="https://github.com/user-attachments/assets/01e3b0df-a8eb-43e5-a3b7-f1bcdb94be8d" />
<img width="864" height="577" alt="image" src="https://github.com/user-attachments/assets/27cd857a-1df7-4249-bb31-f748fe83f5b0" />
<img width="684" height="490" alt="image" src="https://github.com/user-attachments/assets/9804ad33-f379-4ea6-ba91-75b4356ca827" />


## Author

**Nazeya Fareen**  
[GitHub Profile](https://github.com/Nazeya86)  
CSBS Student | Data & Analytics Enthusiast
