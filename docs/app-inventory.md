# Northwind app inventory

## Pages
- dashboard
- products
- territories
- contact
- admin 

## API routes
Admin
- api/users
- api post
- api/get:id
- api/put
Category
- api/get
- api/get:categroyname,orderyear
- api/customerid
 - api/topcustomers
Dashboard
 - api/totals
  - api/salestotals
 - api/get
- api/sales
- api/sales/range
- api/candles
- api/candles/rebuild
- api/candles/weekly
Employee
- api/get
- api/get:id
- api/addemployee
- api/put:id
-api/delete:id
EployeeTerritoryMap
- api/get
Invoice
- api/post
- api/test-email
Login 
- api/get
- api/get:id
- api/post
- api/post:Adduser
- api/post:googlecallback
Orderhistory
- api/get
Products
-api/get
- api/get:search
- api/get:id
- api/post:addproduct
- api/put:id
- api/delete:id

## Database tables
- categories
- customer_customerr_demo
 - customer_demographics
- customers
- employee_territories
- employees
- order_details
- orders
- product_sales_candles
- products
- region
- shippers
- suppliers
- territories
- us_stats
- users
- weekly_sales_candles