-- 1. Total Sales and Profit by Category

SELECT

&nbsp;   category,

&nbsp;   SUM(sales) AS total\_sales,

&nbsp;   SUM(profit) AS total\_profit

FROM superstore\_cleaned

GROUP BY category

ORDER BY total\_sales DESC;





-- 2. Monthly Sales Trend

SELECT

&nbsp;   order\_year,

&nbsp;   order\_month,

&nbsp;   SUM(sales) AS monthly\_sales

FROM superstore\_cleaned

GROUP BY order\_year, order\_month

ORDER BY order\_year, order\_month;





-- 3. Top 10 Products by Profit

SELECT

&nbsp;   product\_name,

&nbsp;   SUM(profit) AS total\_profit

FROM superstore\_cleaned

GROUP BY product\_name

ORDER BY total\_profit DESC

LIMIT 10;





-- 4. Average Shipping Days by Ship Mode

SELECT

&nbsp;   ship\_mode,

&nbsp;   AVG(shipping\_days) AS avg\_shipping\_days

FROM superstore\_cleaned

GROUP BY ship\_mode

ORDER BY avg\_shipping\_days;





-- 5. Discount vs Profit Analysis

SELECT

&nbsp;   discount,

&nbsp;   SUM(profit) AS total\_profit

FROM superstore\_cleaned

GROUP BY discount

ORDER BY discount;



