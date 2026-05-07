# Project Title: Sales review

## Table of Contents
- [Overview](#overview)  
- [Dataset](#Dataset)  
- [Technologies Used](#Technologies-Used)  
- [Installation & Usage](#Installation-&-Usage)  
- [Analysis & Visualizations](#Analysis-&-Visualizations )  

## Overview

A Power PI dashboard created to review the sales performance of a functional company.

Questions Asked:
How are sales preforming?
What are the differences in the different types of sales performance?
How have things changed over time?
Where are the sales being made?


## Dataset
Datasets used: an assortment of tables from ITonlinelearning.
    - Coupons                         Columns: 2      Rows: 4
    - Customers                       Columns: 7      Rows: 263
    - Monthly Sales Targets           Columns: 16     Rows: 1
    - Pivoted Monthly Sales Targets   Columns: 2      Rows: 16 (made from "Monthly Sales Targets" table)
    - Products                        Columns: 6      Rows: 16
    - Returns                         Columns: 7      Rows: 13
    - Sales                           Columns: 16     Rows: 262

Description of tables
    - Coupons: Discount codes & matching percentage of the discount
    - Customers: Customer identities & a customer rating score in the range of 0-5
    - Pivoted Monthly Sales Targets: List of Product codes and monthly sales target for that product
    - Products: List of products, their category & sub-Category, Production cost, and Selling price.
    - Returns: Information on products returned by a customer, from what order, the item, and when
    - Sales: Table of products sold as part of an order, the customer ID & delivery details, a Rating (null, 1-5), quantity sold & price

---

## Technologies Used

Power BI, Excel & Adobe Acrobat
  
---

## Installation & Usage

- 1 Down load repository "Sales Review"
- 2 Open file 'Sales Review.pbix' in Power BI
- 3 You will probably need to update the source files locations. This can be done by
    Select "Transform Data" on the "Home" ribbon.
    Followed by "Data source Settings" on the "Home" ribbon in the Transform application.
    In the "Data source settings” window there is a list of 6 files. for each one in turn:
        Select it and click the "Change Source..." button
        Manually change the path of the file to match the location it is stored on your machine.
    Close the "Data source Settings" window & the select "Close & Apply".
    You may need to wait a few minutes while it updates in the background.
- 4 Save the changes before you start to explore the data.


## Analysis & Visualizations 

This Power BI project is decided to be explored by a user. Lettering them drill down to the level of detail that they are interested in or by selecting the data they wish to see displayed.
Alternatively there is a PDF version called "Sales Review.pdf" that shows all the tabs as pages in this document at the high level. This version is not interactive.


