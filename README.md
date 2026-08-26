# sql-notes-for-beginners
You can read the things in here, read some documentation for the parts you don't get, and do some exercises yourself afterwards to get better at SQL. 

I use PostgreSQL so I recommend that.

Enable autocomplete in whatever environment you are using so that you don't have to type out every little thing.

There is a query analysis tool in pgAdmin's query tool. F7 and SHIFT + F7.

# SELECT column(s)

- FROM a table in a DB.
- DISTINCT -> unique values in a column. Parantheses are not necessary but can be used.
- COUNT ->  count rows. Needs parantheses.
- WHERE -> filter rows. Needs = (not double eq) and single quotes (no double quotes for some reason??) for strings...
- ORDER BY -> sort ASC/DESC based on a column. Should be at the end of a SQL statement as we first want to gather data and sort after that. (ASC is used by default) ORDER BY name ASC,  last_name DESC results in an ordering by name first and then last_name.
- LIMIT -> limit the number of rows returned from a query. Should be at the end of a query.
- BETWEEN / NOT BETWEEN -> value >= low AND value <= high / value < low OR value > high For datetime (timestamped) information the second date's time is not included. Which means if you do BETWEEN 1 AND 5 for some month and year, the time info for the 5th won't show up.
- IN 
- LIKE uses % (match for sequence of characters) and _ (match for any single character) for pattern matching against strings. ILIKE can be used if case insensivity is important. Postgre supports full regex capability, you can check from docs later.

Aggregation -> multiple inputs return a single output.
- Common aggregate functions:
   1. AVG() - returns avg val
   2. COUNT() - returns number of vals (rows)
   3. MAX() - returns max val
   4. MIN() - returns min val
   5. SUM() - returns the sum of all vals
 * Aggregate function calls happen only in the SELECT or the HAVING clauses.

GROUP BY

HAVING allows filtering based on aggregations, they can't be used with WHERE

AS -> create an alias for a result or column (Gets executed at the very end of a query, can only be used in SELECT statements)

JOIN -> JOINs allow us to combine multiple tables together
- INNER JOIN -> intersection of two tables' rows depending on columns, if you write just JOIN then it is treated as an INNER JOIN
- FULL OUTER JOIN -> union to no intersect
- LEFT OUTER JOIN (LEFT JOIN is ok too) -> left to exclusive left
- RIGHT OUTER JOIN -> right to exclusive right, basically the thing you would get if you change the table order on a left outer join anyway...
- CROSS JOIN -> cartesian product of two tables... wonder when that is useful.

UNION -> combine the results of two or more SELECT statements (concat) 

SHOW ALL -> shows runtime parameters of a DB

SHOW TIMEZONE

SELECT NOW()
SELECT TIMEOFDAY()
SELECT CURRENT_TIME
SELECT CURRENT_DATE

EXTRACT() -> extract a component of a date value, EXTRACT(YEAR FROM date_col)

AGE() -> Returns the current age given a timestamp

TO_CHAR() -> Converts data types to text, useful for timestamp formatting, TO_CHAR(date_col, 'mm-dd-yyyy')

Use the docs for math and string functions.

sub queries -> query in a query, two selects, the sub query runs first 

==sub query + IN usage==
SELECT film_id,title FROM film
WHERE film_id IN
(SELECT inventory.film_id FROM rental
JOIN inventory
ON inventory.inventory_id = rental.inventory_id
WHERE return_date BETWEEN '2005-05-29' AND '2005-05-30')
ORDER BY film_id

==EXISTS -> test for existence of rows in a subquery==

SELECT first_name,last_name FROM customer AS c
WHERE EXISTS (
SELECT * FROM payment AS p
WHERE p.customer_id = c.customer_id AND amount > 11
)

Self JOIN -> joining a table with itself, you have to use aliases (there is no SELF JOIN, you just use JOIN)

SELECT filmA.title,filmB.title,filmA.length FROM film AS filmA 
JOIN film AS filmB
ON filmA.film_id != filmB.film_id
AND filmA.length = filmB.length (WHERE is OK too)

---

SELECT memid,surname,firstname,joindate FROM cd.members
WHERE joindate > '2012-09-01'

SELECT facid,SUM(slots) as slots FROM cd.bookings
WHERE TO_CHAR(starttime, 'MONTH') = 'SEPTEMBER'
GROUP BY facid
ORDER BY SUM(slots) DESC

SELECT starttime as start, name
FROM cd.bookings JOIN cd.facilities
ON bookings.facid = facilities.facid
WHERE TO_CHAR(starttime,'YYYY-MM-DD') = '2012-09-21' AND name LIKE '%Tennis Court%'
ORDER BY start

SELECT starttime as start
FROM cd.bookings JOIN cd.members
ON bookings.memid = members.memid
WHERE firstname = 'David' AND surname = 'Farrell'

---

A column's name can be the same as the table name.
# Data Types:

- Boolean
- Character: char, varchar, text
- Numeric -> int and fp numbers
- Temporal -> date, time, timestamp and interval
- UUID (Universally Unique Identifiers)
- Array
- JSON
- Hstore -> k-v pair
- Special types like network addr and geo data

# DB Population:

-  Primary and foreign keys -> Primary keys (PK) are non-null and unique columns in tables that make joining easier. They are used to identify rows uniquely. Foreign keys are columns that uniquely identify a row in another table. They reference the PK of another table. 
- If a table contains a foreign key, it is called a referencing or child table.
- A table that is being referenced by a foreign key is called referenced table or parent table.
- A table can have multiple foreign keys depending on its relationships with other tables.
- Constraints -> rules enforced on columns on a table or the entire table. Prevents invalid data from being entered. Most common column constraints: NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY, CHECK, EXCLUSION. Most common table constraints: CHECK, REFERENCES, UNIQUE(column_list), PRIMARY KEY(column_list)
- CREATE TABLE is used to create tables. SERIAL is used as the PK's data type. SERIAL creates a sequence object which generates integers for us and it doesn't auto adjust which means deleted rows will be easy to track. If the sequence is 1,3,4 then you will know that the row with the ID 2 was deleted.
CREATE TABLE players(
  player_id SERIAL PRIMARY KEY,
  age SMALLINT NOT NULL (can't be blank) 
);

==PK creation==

CREATE TABLE account(
	user_id SERIAL PRIMARY KEY,
	username VARCHAR(50) UNIQUE NOT NULL,
	password VARCHAR(50) NOT NULL,
	email VARCHAR(250) UNIQUE NOT NULL,
	created_on TIMESTAMP NOT NULL,
	last_login TIMESTAMP
)

CREATE TABLE job(
	job_id SERIAL PRIMARY KEY,
	job_name VARCHAR(200) UNIQUE NOT NULL
)

==FK creation==

CREATE TABLE account_job(
	user_id INTEGER REFERENCES account(user_id),
	job_id INTEGER REFERENCES job(job_id),
	hire_date TIMESTAMP
)

INSERT INTO -> Adds rows to a table, directly or from a table. The inserted values must match type and constraint wise. SERIAL data columns (PK) shouldn't be given anything as it will auto-increment.

UPDATE table SET -> Changes a row's chosen columns' values after a WHERE filter (because you don't want to change every row). Use 'RETURNING column_name' to return the updated rows.

DELETE FROM (USING) -> ALWAYS USE WITH WHERE, OTHERWISE IT DELETES EVERY ROW, IT NEEDS A FILTER. Use 'RETURNING column_name' to return the deleted rows.

ALTER TABLE -> add, drop or rename columns, change a column's type, set DEFAULT values for a column, add constraints, rename a table

DROP -> remove a column from a table, this will also remove all indexes and constraints of the column. It won't remove columns in views, triggers, or stored procedures without the additional CASCADE clause (that will remove everything that has a relation with the column so... yeah).

# Conditional Expressions and Procedures

CASE -> if else statements for SQL
General Syntax (used in SELECT, compares against column in the cond):
CASE 
	WHEN cond1 THEN res1
	WHEN cond2 THEN res2
	ELSE some_res 
END

Expression Syntax (used in SELECT, compares against an expr):
CASE expr
	WHEN val1 THEN res1
	WHEN val2 THEN res2
	ELSE some_res 
END

COALESCE() -> func that accepts an unlimited number of arguments, returns the first argument that is not null. If all arguments are null, then null is returned. COALESCE is used a lot with a column and 0 so if a value on that column happens to be null, we can just return 0 instead of seeing nulls on the table.

CAST func/op -> Function/operator used for type conversions.
SELECT CAST('5' AS INTEGER)
SELECT '5'::INTEGER (only available in PostgreSQL)

NULLIF() -> takes in 2 inputs, returns null if both are equal otherwise returns the first argument passed. Generally used to check whether if something is 0. Pass 0 as the second argument, then if the first argument is also 0, you return null. Can be used to evade div by 0 errors, for example. Dividing by null gives a null instead of an error.

View -> A view is a DB object that stores a query. It can be accessed as a virtual table as a result.
CREATE VIEW view_name AS query 

To edit a view:
CREATE OR REPLACE VIEW view_name AS
new_query

To remove a view:
DROP VIEW view_name

You can use psycopg2 or psycopg in Python to interact with databases in PostgreSQL servers.





