# Short Response: Creating Tables and Aggregates

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a data type? Why does it matter what type you assign to a column? Give an example of what could go wrong if you used the wrong type.

**Your answer:**

A data type is an attribute that tells the computer or programming language how data is to be used. It matters what type to a column because it keeps a hold of data integrity. For example, if I store a phone number as a `INT` instead of `VARCHAR`, I lose the leading zero, you cannot format or search for it with string operations.

---

## Question 2

What is a constraint? Name two constraints and explain what each one enforces.

**Your answer:**

A constraint is a strict rule that must be followed for any data that is inserted into a database. 2 examples of constraints are `PRIMARY KEY` and `FOREIGN KEY`. `PRIMARY KEY` - a column that uniquely identifies each row and enforces that the value cannot be `NULL`. `FOREIGN KEY` - the value must exist in the referenced table.

---

## Question 3

What is the difference between `WHERE` and `HAVING`? Can you use both in the same query? If so, what does each one do?

**Your answer:**

`WHERE` and `HAVING` filter data at different stages of query execution, and both can be used together in the same query. `WHERE` filters individual rows before grouping, for example, excluding cancelled orders. `HAVING` then filters groups after aggregation, for example, filtering out customer groups with total spending below $100.

---

## Question 4

What is a seed file? Why is seeding important when working on a team?

**Your answer:**

Seed files are scripts that populate a database with a predefined set of sample or starter data. This is important on a team, as it allows every developer to work with the same consistent dataset, making it easier to test for bugs and features. Overall, removing the need for developers to manually create test data.

---

## Question 5

You have a table called `orders` with a `customer_name` column and a `total` column. Write a SQL query that shows each customer's total spending, but only includes customers who have spent more than $100 in total.

```sql
-- Your query here
SELECT customer_name, SUM(total) AS total_spent
FROM orders
GROUP BY customer_name
HAVING SUM(total) > 100;
```
This query groups all orders by a `customer_name` and calculates each customer's total spending using `SUM(total)`. `HAVING` then filters these grouped results to only include customers whose total spending is over $100. 
