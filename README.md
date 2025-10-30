# Task 7: Simple Sales Summary

This project is my solution for Task 7 of the Elevate Labs internship. The goal was to pull data from a small database and create a simple sales report.

## What I Did

In simple terms, here's what this code does:

1.  Connected to a Database: I used Python to connect to a small SQLite database file called `sales_data.db`.
2.  Asked a Question: I used an SQL query to "ask" the database: "Can you please add up the total quantity and calculate the total revenue for each product?"
3.  Organized the Answer: I used the Pandas library to take the database's answer and put it into a clean, easy-to-read table.
4.  Showed the Results: I printed this summary table to the console.
5.  Made a Picture: I used Matplotlib to turn the "revenue" column from that table into a simple bar chart, making it easy to see which products made the most money. This chart was then saved as `sales_chart.png`.

## Files in this Repository

* **`task7.ipynb`:** The main Python script that does all the work.
* **`sales_data.ipynb`:** A helper script I used one time to create the `sales_data.db` file and fill it with sample data.
* **`sales_data.db`:** The actual database file.
* **`sales_chart.png`:** The final bar chart image that the script creates.
* **`README.md`:** This file you're reading!
