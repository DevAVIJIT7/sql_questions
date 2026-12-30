# 100 intermediate and advanced PostgreSQL SQL exercises

Dataset: [Neon PostgreSQL Employees sample database](https://github.com/neondatabase/postgres-sample-dbs).

Each exercise contains a question, a PostgreSQL answer and a short explanation. No introductory SELECT exercises.

## Schema and assumptions

Run this once in your SQL session (or set the search path in your client):

```sql
SET search_path TO employees, public;
```

Tables used: `employee`, `department`, `department_employee`, `department_manager`, `salary`, `title`.

- `employee.id` is the employee key; other employee tables use `employee_id`.
- `department.id` joins to `department_id`; salary uses `amount`.
- Date intervals are treated as half-open: `[from_date, to_date)`.
- A far-future end date (usually 9999-01-01) represents an open-ended record; some title end dates may be NULL.
- Current means effective on `CURRENT_DATE`. Historical sample data may have few or no matches for some current-date queries. Substitute a fixed historical date in all predicates for a historical snapshot.
- Salary is treated as an annual pay level for payroll examples; currency and units are not specified.
- A department manager is not necessarily an employee's direct manager. There is no direct reporting hierarchy in this schema.
- Title changes are not necessarily promotions. The sample may contain inconsistencies; overlapping histories can multiply rows. Some snapshot queries assume one active salary and department assignment per employee.
- These are answer queries, not results verified against your local database. Large historical joins may be expensive; inspect plans and test on a small date range first.

## Intermediate (1–50)

### 1. Which departments have the most current employees?

**SQL answer**

```sql
SELECT d.dept_name, count(*) AS headcount
FROM department d JOIN department_employee de ON de.department_id=d.id
WHERE de.from_date <= current_date AND de.to_date > current_date
GROUP BY d.id,d.dept_name ORDER BY headcount DESC;
```

**Explanation:** Counts active assignments by department.

### 2. Find the three highest distinct salaries in each department today.

**SQL answer**

```sql
WITH x AS (
 SELECT de.department_id,s.amount, dense_rank() OVER
 (PARTITION BY de.department_id ORDER BY s.amount DESC) AS r
 FROM department_employee de JOIN salary s USING(employee_id)
 WHERE current_date >= de.from_date AND current_date < de.to_date
 AND current_date >= s.from_date AND current_date < s.to_date
) SELECT DISTINCT department_id,amount FROM x WHERE r<=3 ORDER BY 1,2 DESC;
```

**Explanation:** Dense rank preserves ties without skipping salary levels.

### 3. Find employees paid above their current department average.

**SQL answer**

```sql
WITH x AS (
 SELECT e.id,de.department_id,s.amount,avg(s.amount) OVER(PARTITION BY de.department_id) AS avg_pay
 FROM employee e JOIN department_employee de ON de.employee_id=e.id
 JOIN salary s ON s.employee_id=e.id
 WHERE current_date>=de.from_date AND current_date<de.to_date
 AND current_date>=s.from_date AND current_date<s.to_date
) SELECT * FROM x WHERE amount>avg_pay;
```

**Explanation:** A window average retains individual employee rows.

### 4. Which employees have worked in more than one department?

**SQL answer**

```sql
SELECT employee_id,count(DISTINCT department_id) AS departments
FROM department_employee GROUP BY employee_id HAVING count(DISTINCT department_id)>1;
```

**Explanation:** Counts distinct historical department assignments.

### 5. Find the latest salary record for every employee.

**SQL answer**

```sql
SELECT DISTINCT ON(employee_id) employee_id,amount,from_date,to_date
FROM salary ORDER BY employee_id,from_date DESC;
```

**Explanation:** DISTINCT ON selects the most recent record per employee.

### 6. Find employees whose latest salary exceeds their first salary.

**SQL answer**

```sql
WITH x AS (
 SELECT employee_id,amount,
 first_value(amount) OVER(PARTITION BY employee_id ORDER BY from_date) AS first_pay,
 row_number() OVER(PARTITION BY employee_id ORDER BY from_date DESC) AS rn
 FROM salary
) SELECT employee_id,first_pay,amount AS last_pay FROM x WHERE rn=1 AND amount>first_pay;
```

**Explanation:** Compares the first and last recorded salaries.

### 7. Calculate salary growth percentage between consecutive records.

**SQL answer**

```sql
WITH x AS (
 SELECT employee_id,from_date,amount,lag(amount) OVER(PARTITION BY employee_id ORDER BY from_date) AS prev
 FROM salary
) SELECT *,round(100.0*(amount-prev)/nullif(prev,0),2) AS growth_pct FROM x WHERE prev IS NOT NULL;
```

**Explanation:** LAG retrieves the preceding salary.

### 8. Find employees with at least five salary increases.

**SQL answer**

```sql
WITH x AS (
 SELECT employee_id,amount,lag(amount) OVER(PARTITION BY employee_id ORDER BY from_date) AS prev FROM salary
) SELECT employee_id,count(*) AS increases FROM x WHERE amount>prev
GROUP BY employee_id HAVING count(*)>=5;
```

**Explanation:** Counts positive changes, not merely salary records.

### 9. Find the most common job title by current department.

**SQL answer**

```sql
WITH x AS (
 SELECT de.department_id,t.title,count(DISTINCT t.employee_id) AS n
 FROM department_employee de JOIN title t USING(employee_id)
 WHERE current_date>=de.from_date AND current_date<de.to_date
 AND current_date>=t.from_date AND (t.to_date IS NULL OR current_date<t.to_date)
 GROUP BY de.department_id,t.title
), r AS (SELECT *,dense_rank() OVER(PARTITION BY department_id ORDER BY n DESC) AS rk FROM x)
SELECT * FROM r WHERE rk=1;
```

**Explanation:** Ranks title frequencies within each department.

### 10. Find employees hired in the same year as their first recorded title.

**SQL answer**

```sql
WITH x AS (SELECT employee_id,min(from_date) AS first_title FROM title GROUP BY employee_id)
SELECT e.id,e.hire_date,x.first_title FROM employee e JOIN x ON x.employee_id=e.id
WHERE extract(year FROM e.hire_date)=extract(year FROM x.first_title);
```

**Explanation:** Compares the hire year with the earliest title year.

### 11. Find the average latest salary by gender.

**SQL answer**

```sql
WITH x AS (SELECT DISTINCT ON(employee_id) employee_id,amount FROM salary ORDER BY employee_id,from_date DESC)
SELECT e.gender,avg(x.amount) AS avg_pay FROM employee e JOIN x ON x.employee_id=e.id GROUP BY e.gender;
```

**Explanation:** Uses one latest salary per employee.

### 12. Find employees whose latest salary is above the company median.

**SQL answer**

```sql
WITH x AS (SELECT DISTINCT ON(employee_id) employee_id,amount FROM salary ORDER BY employee_id,from_date DESC),
 m AS (SELECT percentile_cont(0.5) WITHIN GROUP(ORDER BY amount) AS median FROM x)
SELECT x.* FROM x CROSS JOIN m WHERE x.amount>m.median;
```

**Explanation:** Computes the median over latest salaries.

### 13. Find departments with more than 20% of the current workforce.

**SQL answer**

```sql
WITH x AS (
 SELECT department_id,count(DISTINCT employee_id) AS n FROM department_employee
 WHERE current_date>=from_date AND current_date<to_date GROUP BY department_id
) SELECT *,100.0*n/nullif(sum(n) OVER(),0) AS pct FROM x
WHERE n>0.2*(SELECT sum(n) FROM x);
```

**Explanation:** Uses assignment counts as the workforce denominator.

### 14. Find employees who have held at least three distinct titles.

**SQL answer**

```sql
SELECT employee_id,count(DISTINCT title) AS titles FROM title
GROUP BY employee_id HAVING count(DISTINCT title)>=3;
```

**Explanation:** Counts distinct titles across employment history.

### 15. Find the average salary increase per employee.

**SQL answer**

```sql
WITH x AS (
 SELECT employee_id,amount-lag(amount) OVER(PARTITION BY employee_id ORDER BY from_date) AS delta FROM salary
) SELECT employee_id,avg(delta) AS avg_change FROM x WHERE delta IS NOT NULL GROUP BY employee_id;
```

**Explanation:** Averages consecutive changes, including any decreases.

### 16. Find employees with a salary decrease.

**SQL answer**

```sql
WITH x AS (
 SELECT *,lag(amount) OVER(PARTITION BY employee_id ORDER BY from_date) AS prev FROM salary
) SELECT employee_id,from_date,prev,amount FROM x WHERE amount<prev;
```

**Explanation:** Identifies negative changes between records.

### 17. Find the longest salary interval per employee, excluding open-ended records.

**SQL answer**

```sql
WITH x AS (
 SELECT *,row_number() OVER(PARTITION BY employee_id ORDER BY to_date-from_date DESC,from_date) AS rn
 FROM salary WHERE to_date<date '9999-01-01'
) SELECT employee_id,amount,from_date,to_date FROM x WHERE rn=1;
```

**Explanation:** Ranks finite intervals by duration.

### 18. Find the number of hires per month by year.

**SQL answer**

```sql
SELECT date_trunc('month',hire_date)::date AS month,count(*) AS hires
FROM employee GROUP BY 1 ORDER BY 1;
```

**Explanation:** Aggregates hires into monthly buckets.

### 19. Find the top five departments by latest salary payroll.

**SQL answer**

```sql
WITH s AS (SELECT DISTINCT ON(employee_id) employee_id,amount FROM salary ORDER BY employee_id,from_date DESC)
SELECT d.dept_name,sum(s.amount) AS payroll FROM department_employee de
JOIN department d ON d.id=de.department_id JOIN s USING(employee_id)
WHERE current_date>=de.from_date AND current_date<de.to_date
GROUP BY d.id,d.dept_name ORDER BY payroll DESC LIMIT 5;
```

**Explanation:** Uses latest pay for currently assigned employees; not necessarily current pay.

### 20. Find employees who have never been department managers.

**SQL answer**

```sql
SELECT e.id,e.first_name,e.last_name FROM employee e
WHERE NOT EXISTS(SELECT 1 FROM department_manager m WHERE m.employee_id=e.id);
```

**Explanation:** An anti-join excludes anyone with a manager record.

### 21. Find employees who managed more than one department.

**SQL answer**

```sql
SELECT employee_id,count(DISTINCT department_id) AS departments FROM department_manager
GROUP BY employee_id HAVING count(DISTINCT department_id)>1;
```

**Explanation:** Counts distinct managed departments.

### 22. Find the average age at hire by gender.

**SQL answer**

```sql
SELECT gender,avg(extract(year FROM age(hire_date,birth_date))) AS avg_age
FROM employee GROUP BY gender;
```

**Explanation:** Computes completed years of age at hire.

### 23. Find employees hired before their first salary record.

**SQL answer**

```sql
WITH s AS (SELECT employee_id,min(from_date) AS first_pay FROM salary GROUP BY employee_id)
SELECT e.id,e.hire_date,s.first_pay FROM employee e JOIN s ON s.employee_id=e.id WHERE e.hire_date<s.first_pay;
```

**Explanation:** Compares hire dates with salary history coverage.

### 24. Find the highest paid employee in each department today, including ties.

**SQL answer**

```sql
WITH x AS (
 SELECT de.department_id,e.id,e.first_name,s.amount,
 rank() OVER(PARTITION BY de.department_id ORDER BY s.amount DESC) AS r
 FROM department_employee de JOIN employee e ON e.id=de.employee_id JOIN salary s ON s.employee_id=e.id
 WHERE current_date>=de.from_date AND current_date<de.to_date
 AND current_date>=s.from_date AND current_date<s.to_date
) SELECT * FROM x WHERE r=1;
```

**Explanation:** RANK retains tied highest earners.

### 25. Find the second highest distinct salary per department today.

**SQL answer**

```sql
WITH x AS (
 SELECT de.department_id,s.amount,dense_rank() OVER(PARTITION BY de.department_id ORDER BY s.amount DESC) r
 FROM department_employee de JOIN salary s USING(employee_id)
 WHERE current_date>=de.from_date AND current_date<de.to_date AND current_date>=s.from_date AND current_date<s.to_date
) SELECT DISTINCT department_id,amount FROM x WHERE r=2;
```

**Explanation:** Dense rank finds the second distinct pay level.

### 26. Find departments whose current average salary exceeds the company average.

**SQL answer**

```sql
WITH x AS (
 SELECT de.department_id,s.amount FROM department_employee de JOIN salary s USING(employee_id)
 WHERE current_date>=de.from_date AND current_date<de.to_date AND current_date>=s.from_date AND current_date<s.to_date
) SELECT department_id,avg(amount) AS avg_pay FROM x GROUP BY department_id
HAVING avg(amount)>(SELECT avg(amount) FROM x);
```

**Explanation:** Compares department means with the employee-weighted company mean.

### 27. Find the salary gap between each employee and their department maximum today.

**SQL answer**

```sql
SELECT de.employee_id,de.department_id,s.amount,
 max(s.amount) OVER(PARTITION BY de.department_id)-s.amount AS gap
FROM department_employee de JOIN salary s USING(employee_id)
WHERE current_date>=de.from_date AND current_date<de.to_date AND current_date>=s.from_date AND current_date<s.to_date;
```

**Explanation:** Window maximum gives the distance from the top.

### 28. Find the bottom 10% of current salaries within each department.

**SQL answer**

```sql
WITH x AS (
 SELECT de.employee_id,de.department_id,s.amount,percent_rank() OVER(PARTITION BY de.department_id ORDER BY s.amount) AS pr
 FROM department_employee de JOIN salary s USING(employee_id)
 WHERE current_date>=de.from_date AND current_date<de.to_date AND current_date>=s.from_date AND current_date<s.to_date
) SELECT * FROM x WHERE pr<=0.1;
```

**Explanation:** Percent rank includes ties at the cutoff.

### 29. Find the median current salary per department.

**SQL answer**

```sql
SELECT de.department_id,percentile_cont(0.5) WITHIN GROUP(ORDER BY s.amount) AS median
FROM department_employee de JOIN salary s USING(employee_id)
WHERE current_date>=de.from_date AND current_date<de.to_date AND current_date>=s.from_date AND current_date<s.to_date
GROUP BY de.department_id;
```

**Explanation:** Continuous percentile interpolates the median.

### 30. Find current salary quartile bands per department.

**SQL answer**

```sql
SELECT de.employee_id,de.department_id,s.amount,
 ntile(4) OVER(PARTITION BY de.department_id ORDER BY s.amount,de.employee_id) AS quartile
FROM department_employee de JOIN salary s USING(employee_id)
WHERE current_date>=de.from_date AND current_date<de.to_date AND current_date>=s.from_date AND current_date<s.to_date;
```

**Explanation:** NTILE makes approximately equal-sized groups; ties can split.

### 31. Find employees whose latest salary is at least twice their first.

**SQL answer**

```sql
WITH x AS (
 SELECT employee_id,amount,first_value(amount) OVER(PARTITION BY employee_id ORDER BY from_date) AS initial,
 row_number() OVER(PARTITION BY employee_id ORDER BY from_date DESC) AS rn FROM salary
) SELECT employee_id,initial,amount AS latest FROM x WHERE rn=1 AND amount>=2*initial;
```

**Explanation:** Compares endpoints of each salary history.

### 32. Find employees with the largest absolute salary growth.

**SQL answer**

```sql
WITH x AS (
 SELECT employee_id,first_value(amount) OVER(PARTITION BY employee_id ORDER BY from_date) AS initial,
 amount,row_number() OVER(PARTITION BY employee_id ORDER BY from_date DESC) AS rn FROM salary
) SELECT employee_id,initial,amount,amount-initial AS growth FROM x WHERE rn=1 ORDER BY growth DESC LIMIT 20;
```

**Explanation:** Ranks absolute growth rather than percentage growth.

### 33. Find employees with the largest percentage salary growth.

**SQL answer**

```sql
WITH x AS (
 SELECT employee_id,amount,first_value(amount) OVER(PARTITION BY employee_id ORDER BY from_date) AS initial,
 row_number() OVER(PARTITION BY employee_id ORDER BY from_date DESC) AS rn FROM salary
) SELECT employee_id,round(100.0*(amount-initial)/nullif(initial,0),2) AS growth_pct
FROM x WHERE rn=1 ORDER BY growth_pct DESC NULLS LAST LIMIT 20;
```

**Explanation:** Normalizes growth by starting salary.

### 34. Find salary records that are new personal highs.

**SQL answer**

```sql
WITH x AS (
 SELECT *,max(amount) OVER(PARTITION BY employee_id ORDER BY from_date
 ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING) AS prior_max FROM salary
) SELECT * FROM x WHERE prior_max IS NULL OR amount>prior_max;
```

**Explanation:** Compares each salary with all earlier salaries.

### 35. Find the first salary increase date for each employee.

**SQL answer**

```sql
WITH x AS (
 SELECT *,lag(amount) OVER(PARTITION BY employee_id ORDER BY from_date) AS prev FROM salary
) SELECT employee_id,min(from_date) AS first_increase FROM x WHERE amount>prev GROUP BY employee_id;
```

**Explanation:** Filters positive changes before taking the earliest date.

### 36. Find the longest streak of consecutive salary increases per employee.

**SQL answer**

```sql
WITH x AS (
 SELECT *,lag(amount) OVER(PARTITION BY employee_id ORDER BY from_date) AS prev FROM salary
), y AS (
 SELECT *,sum(CASE WHEN amount>prev THEN 0 ELSE 1 END)
 OVER(PARTITION BY employee_id ORDER BY from_date) AS grp FROM x
), z AS (
 SELECT employee_id,grp,count(*) AS streak FROM y WHERE amount>prev GROUP BY employee_id,grp
) SELECT employee_id,max(streak) AS longest_streak FROM z GROUP BY employee_id;
```

**Explanation:** Non-increases start new islands.

### 37. Find employees with salary changes in consecutive calendar years.

**SQL answer**

```sql
WITH x AS (
 SELECT employee_id,from_date,amount,lag(amount) OVER(PARTITION BY employee_id ORDER BY from_date) AS prev FROM salary
), y AS (
 SELECT DISTINCT employee_id,extract(year FROM from_date)::int AS yr FROM x WHERE amount<>prev
), z AS (
 SELECT *,yr-row_number() OVER(PARTITION BY employee_id ORDER BY yr) AS grp FROM y
) SELECT employee_id,min(yr) AS start_year,max(yr) AS end_year,count(*) AS years
FROM z GROUP BY employee_id,grp HAVING count(*)>=3;
```

**Explanation:** Year minus row number groups consecutive years.

### 38. Find average salary increase by year.

**SQL answer**

```sql
WITH x AS (
 SELECT from_date,amount,lag(amount) OVER(PARTITION BY employee_id ORDER BY from_date) AS prev FROM salary
) SELECT extract(year FROM from_date) AS yr,avg(amount-prev) AS avg_increase
FROM x WHERE amount>prev GROUP BY 1 ORDER BY 1;
```

**Explanation:** Averages positive changes by effective year.

### 39. Find year-over-year change in number of hires.

**SQL answer**

```sql
WITH x AS (
 SELECT extract(year FROM hire_date)::int AS yr,count(*) AS n FROM employee GROUP BY 1
), y AS (SELECT *,lag(yr) OVER(ORDER BY yr) AS prev_yr,lag(n) OVER(ORDER BY yr) AS prev_n FROM x)
SELECT *,round(100.0*(n-prev_n)/nullif(prev_n,0),2) AS growth_pct FROM y WHERE yr=prev_yr+1;
```

**Explanation:** Only compares adjacent observed years.

### 40. Find the busiest hiring month in each year.

**SQL answer**

```sql
WITH x AS (
 SELECT date_trunc('year',hire_date) AS yr,date_trunc('month',hire_date) AS mo,count(*) AS n
 FROM employee GROUP BY 1,2
), y AS (SELECT *,dense_rank() OVER(PARTITION BY yr ORDER BY n DESC) AS r FROM x)
SELECT * FROM y WHERE r=1;
```

**Explanation:** Ranks monthly hiring counts within years.

### 41. Find a three-month rolling average of hires.

**SQL answer**

```sql
WITH bounds AS (
 SELECT date_trunc('month',min(hire_date)) AS lo,date_trunc('month',max(hire_date)) AS hi FROM employee
), months AS (SELECT generate_series(lo,hi,interval '1 month') AS mo FROM bounds),
 x AS (SELECT date_trunc('month',hire_date) AS mo,count(*) AS n FROM employee GROUP BY 1)
SELECT m.mo,coalesce(x.n,0) AS hires,
 avg(coalesce(x.n,0)) OVER(ORDER BY m.mo ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS rolling_avg
FROM months m LEFT JOIN x USING(mo) ORDER BY m.mo;
```

**Explanation:** Fills missing months before computing the rolling average.

### 42. Find employees hired in the same month as their department manager began managing.

**SQL answer**

```sql
SELECT DISTINCT e.id,de.department_id,m.employee_id AS manager_id
FROM employee e JOIN department_employee de ON de.employee_id=e.id
 AND e.hire_date>=de.from_date AND e.hire_date<de.to_date
JOIN department_manager m ON m.department_id=de.department_id
 AND e.hire_date>=m.from_date AND e.hire_date<m.to_date
WHERE date_trunc('month',e.hire_date)=date_trunc('month',m.from_date) AND e.id<>m.employee_id;
```

**Explanation:** Matches department and manager as of hire.

### 43. Find the first department for each employee.

**SQL answer**

```sql
SELECT DISTINCT ON(employee_id) employee_id,department_id,from_date
FROM department_employee ORDER BY employee_id,from_date,department_id;
```

**Explanation:** Orders assignments chronologically with a deterministic tie-break.

### 44. Find employees who changed department within two years of hire.

**SQL answer**

```sql
WITH x AS (
 SELECT *,row_number() OVER(PARTITION BY employee_id ORDER BY from_date,department_id) AS rn
 FROM department_employee
) SELECT e.id,x.department_id,x.from_date FROM x JOIN employee e ON e.id=x.employee_id
WHERE x.rn=2 AND x.from_date<e.hire_date+interval '2 years';
```

**Explanation:** The second assignment indicates a department change in this schema.

### 45. Find department transfers by year.

**SQL answer**

```sql
WITH x AS (
 SELECT *,lag(department_id) OVER(PARTITION BY employee_id ORDER BY from_date,department_id) AS prev
 FROM department_employee
) SELECT extract(year FROM from_date) AS yr,count(*) AS transfers FROM x
WHERE prev IS NOT NULL AND prev<>department_id GROUP BY 1 ORDER BY 1;
```

**Explanation:** Counts changes between consecutive assignments.

### 46. Find employees with the longest first department tenure.

**SQL answer**

```sql
WITH x AS (
 SELECT *,row_number() OVER(PARTITION BY employee_id ORDER BY from_date,department_id) AS rn
 FROM department_employee
) SELECT employee_id,department_id,to_date-from_date AS days
FROM x WHERE rn=1 AND to_date<date '9999-01-01' ORDER BY days DESC LIMIT 20;
```

**Explanation:** Excludes open-ended assignments from duration ranking.

### 47. Find employees who moved departments without a date gap.

**SQL answer**

```sql
WITH x AS (
 SELECT *,lag(to_date) OVER(PARTITION BY employee_id ORDER BY from_date,department_id) AS prev_end,
 lag(department_id) OVER(PARTITION BY employee_id ORDER BY from_date,department_id) AS prev_dept
 FROM department_employee
) SELECT employee_id,prev_dept,department_id,from_date FROM x
WHERE prev_end=from_date AND prev_dept<>department_id;
```

**Explanation:** Adjacent half-open intervals meet on the transfer date.

### 48. Find department assignment gaps for each employee.

**SQL answer**

```sql
WITH x AS (
 SELECT *,lag(to_date) OVER(PARTITION BY employee_id ORDER BY from_date,department_id) AS prev_end
 FROM department_employee
) SELECT employee_id,prev_end,from_date,from_date-prev_end AS gap_days FROM x WHERE from_date>prev_end;
```

**Explanation:** Compares each start with the previous end; overlaps require separate handling.

### 49. Find overlapping department assignments.

**SQL answer**

```sql
SELECT a.employee_id,a.department_id AS dept_a,b.department_id AS dept_b,
 greatest(a.from_date,b.from_date) AS overlap_start,least(a.to_date,b.to_date) AS overlap_end
FROM department_employee a JOIN department_employee b ON a.employee_id=b.employee_id
 AND a.department_id<b.department_id AND a.from_date<b.to_date AND b.from_date<a.to_date;
```

**Explanation:** Uses half-open interval intersection and avoids duplicate pairs.

### 50. Find employees who returned to their original department after a transfer.

**SQL answer**

```sql
WITH x AS (
 SELECT *,first_value(department_id) OVER(PARTITION BY employee_id ORDER BY from_date,department_id) AS first_dept,
 lag(department_id) OVER(PARTITION BY employee_id ORDER BY from_date,department_id) AS prev
 FROM department_employee
) SELECT employee_id,department_id,from_date FROM x WHERE department_id=first_dept AND prev<>first_dept;
```

**Explanation:** Compares each assignment with the first and previous department.


## Advanced (51–100)

### 51. Find the department with the most transfers in each year.

**SQL answer**

```sql
WITH x AS (
 SELECT *,lag(department_id) OVER(PARTITION BY employee_id ORDER BY from_date,department_id) AS prev
 FROM department_employee
), y AS (
 SELECT extract(year FROM from_date) AS yr,department_id,count(*) AS n FROM x
 WHERE prev IS NOT NULL AND prev<>department_id GROUP BY 1,2
), z AS (SELECT *,dense_rank() OVER(PARTITION BY yr ORDER BY n DESC) AS r FROM y)
SELECT * FROM z WHERE r=1;
```

**Explanation:** Ranks destination departments by annual transfers.

### 52. Find employees with at least three department assignments.

**SQL answer**

```sql
SELECT employee_id,count(*) AS assignments FROM department_employee
GROUP BY employee_id HAVING count(*)>=3 ORDER BY assignments DESC;
```

**Explanation:** Counts assignment records rather than distinct departments.

### 53. Find managers with the longest total management tenure.

**SQL answer**

```sql
SELECT employee_id,sum(to_date-from_date) AS days
FROM department_manager WHERE to_date<date '9999-01-01'
GROUP BY employee_id ORDER BY days DESC LIMIT 20;
```

**Explanation:** Sums completed management intervals; overlapping intervals may double-count.

### 54. Find current managers and their department headcounts.

**SQL answer**

```sql
SELECT m.employee_id,d.dept_name,count(DISTINCT de.employee_id) AS headcount
FROM department_manager m JOIN department d ON d.id=m.department_id
LEFT JOIN department_employee de ON de.department_id=m.department_id
 AND current_date>=de.from_date AND current_date<de.to_date
WHERE current_date>=m.from_date AND current_date<m.to_date
GROUP BY m.employee_id,d.id,d.dept_name;
```

**Explanation:** Counts active department assignments, including the manager if assigned.

### 55. Find salary of a manager when management started.

**SQL answer**

```sql
SELECT m.employee_id,m.department_id,m.from_date,s.amount
FROM department_manager m JOIN salary s ON s.employee_id=m.employee_id
 AND m.from_date>=s.from_date AND m.from_date<s.to_date;
```

**Explanation:** Temporal join selects salary effective on the start date.

### 56. Find managers paid less than their department average when appointed.

**SQL answer**

```sql
SELECT m.employee_id,m.department_id,m.from_date,ms.amount,a.avg_pay
FROM department_manager m JOIN salary ms ON ms.employee_id=m.employee_id
 AND m.from_date>=ms.from_date AND m.from_date<ms.to_date
CROSS JOIN LATERAL (
 SELECT avg(s.amount) AS avg_pay FROM department_employee de JOIN salary s USING(employee_id)
 WHERE de.department_id=m.department_id AND m.from_date>=de.from_date AND m.from_date<de.to_date
 AND m.from_date>=s.from_date AND m.from_date<s.to_date
) a WHERE ms.amount<a.avg_pay;
```

**Explanation:** Compares manager pay with the department snapshot at appointment.

### 57. Find management appointments with a salary increase within 30 days.

**SQL answer**

```sql
SELECT m.employee_id,m.department_id,m.from_date,s.amount AS before_pay,n.amount AS after_pay
FROM department_manager m JOIN salary s ON s.employee_id=m.employee_id
 AND m.from_date-1>=s.from_date AND m.from_date-1<s.to_date
JOIN salary n ON n.employee_id=m.employee_id AND n.from_date>=m.from_date
 AND n.from_date<=m.from_date+30 AND n.amount>s.amount;
```

**Explanation:** Looks for higher pay records starting within 30 days of appointment.

### 58. Find employees who were both managers and held a specific title during management.

**SQL answer**

```sql
SELECT DISTINCT m.employee_id,m.department_id,t.title
FROM department_manager m JOIN title t ON t.employee_id=m.employee_id
 AND t.from_date<m.to_date AND coalesce(t.to_date,date '9999-12-31')>m.from_date;
```

**Explanation:** Intersects title and management periods.

### 59. Find manager changes by department.

**SQL answer**

```sql
SELECT department_id,employee_id,from_date,
 lag(employee_id) OVER(PARTITION BY department_id ORDER BY from_date,employee_id) AS previous_manager
FROM department_manager ORDER BY department_id,from_date;
```

**Explanation:** LAG identifies the previous manager in chronological order.

### 60. Find departments with the most manager appointments.

**SQL answer**

```sql
SELECT d.dept_name,count(*) AS appointments FROM department_manager m
JOIN department d ON d.id=m.department_id GROUP BY d.id,d.dept_name ORDER BY appointments DESC;
```

**Explanation:** Counts management appointment records.

### 61. Find the longest title tenure per employee.

**SQL answer**

```sql
WITH x AS (
 SELECT *,row_number() OVER(PARTITION BY employee_id ORDER BY to_date-from_date DESC,from_date,title) AS rn
 FROM title WHERE to_date IS NOT NULL AND to_date<date '9999-01-01'
) SELECT employee_id,title,from_date,to_date,to_date-from_date AS days FROM x WHERE rn=1;
```

**Explanation:** Ranks completed title periods.

### 62. Find the first title after each employee's hire.

**SQL answer**

```sql
SELECT DISTINCT ON(employee_id) employee_id,title,from_date
FROM title ORDER BY employee_id,from_date,title;
```

**Explanation:** Selects earliest recorded title, not necessarily the hire-day title.

### 63. Find employees with title changes but no salary increase at the change date.

**SQL answer**

```sql
WITH x AS (
 SELECT *,lag(title) OVER(PARTITION BY employee_id ORDER BY from_date,title) AS prev_title FROM title
) SELECT x.employee_id,x.prev_title,x.title,x.from_date,b.amount AS before_pay,a.amount AS after_pay
FROM x JOIN salary b ON b.employee_id=x.employee_id AND x.from_date-1>=b.from_date AND x.from_date-1<b.to_date
JOIN salary a ON a.employee_id=x.employee_id AND x.from_date>=a.from_date AND x.from_date<a.to_date
WHERE x.prev_title<>x.title AND a.amount<=b.amount;
```

**Explanation:** Compares salary immediately before and on the title change date.

### 64. Find salary increases occurring on a title change date.

**SQL answer**

```sql
WITH x AS (
 SELECT *,lag(amount) OVER(PARTITION BY employee_id ORDER BY from_date) AS prev FROM salary
) SELECT x.employee_id,x.from_date,x.prev,x.amount,t.title
FROM x JOIN title t ON t.employee_id=x.employee_id AND t.from_date=x.from_date
WHERE x.amount>x.prev;
```

**Explanation:** Matches pay changes and title starts on the same day.

### 65. Find average salary increase associated with each new title.

**SQL answer**

```sql
WITH x AS (
 SELECT *,lag(amount) OVER(PARTITION BY employee_id ORDER BY from_date) AS prev FROM salary
) SELECT t.title,avg(x.amount-x.prev) AS avg_increase,count(*) AS events
FROM x JOIN title t ON t.employee_id=x.employee_id AND t.from_date=x.from_date
WHERE x.amount>x.prev GROUP BY t.title;
```

**Explanation:** Measures increases coinciding with title starts; not proof of causation.

### 66. Find employees who changed title at least twice.

**SQL answer**

```sql
WITH x AS (
 SELECT employee_id,title,lag(title) OVER(PARTITION BY employee_id ORDER BY from_date,title) AS prev FROM title
) SELECT employee_id,count(*) AS changes FROM x WHERE prev<>title
GROUP BY employee_id HAVING count(*)>=2;
```

**Explanation:** Counts changes in title labels, not repeated records.

### 67. Find employees whose title changed within one year of hire.

**SQL answer**

```sql
WITH x AS (
 SELECT *,lag(title) OVER(PARTITION BY employee_id ORDER BY from_date,title) AS prev FROM title
) SELECT x.employee_id,x.prev,x.title,x.from_date FROM x JOIN employee e ON e.id=x.employee_id
WHERE x.prev<>x.title AND x.from_date<e.hire_date+interval '1 year';
```

**Explanation:** Measures early title changes, not necessarily promotions.

### 68. Find the most common title transitions.

**SQL answer**

```sql
WITH x AS (
 SELECT employee_id,title,lag(title) OVER(PARTITION BY employee_id ORDER BY from_date,title) AS prev FROM title
) SELECT prev,title,count(*) AS n FROM x WHERE prev<>title GROUP BY prev,title ORDER BY n DESC LIMIT 20;
```

**Explanation:** Aggregates ordered pairs of consecutive titles.

### 69. Find average time spent in each completed title.

**SQL answer**

```sql
SELECT title,avg(to_date-from_date) AS avg_days FROM title
WHERE to_date IS NOT NULL AND to_date<date '9999-01-01' GROUP BY title ORDER BY avg_days DESC;
```

**Explanation:** Excludes open-ended title periods.

### 70. Find employees with overlapping title records.

**SQL answer**

```sql
SELECT a.employee_id,a.title AS title_a,b.title AS title_b,a.from_date,b.from_date
FROM title a JOIN title b ON a.employee_id=b.employee_id
 AND (a.from_date,a.title)<(b.from_date,b.title)
 AND a.from_date<coalesce(b.to_date,date '9999-12-31')
 AND b.from_date<coalesce(a.to_date,date '9999-12-31');
```

**Explanation:** Detects intersecting title intervals without double-counting pairs.

### 71. Find current employees paid more than their department manager.

**SQL answer**

```sql
SELECT de.employee_id,de.department_id,s.amount,m.employee_id AS manager_id,ms.amount AS manager_pay
FROM department_employee de JOIN salary s USING(employee_id)
JOIN department_manager m ON m.department_id=de.department_id
JOIN salary ms ON ms.employee_id=m.employee_id
WHERE de.employee_id<>m.employee_id AND current_date>=de.from_date AND current_date<de.to_date
AND current_date>=m.from_date AND current_date<m.to_date
AND current_date>=s.from_date AND current_date<s.to_date AND current_date>=ms.from_date AND current_date<ms.to_date
AND s.amount>ms.amount;
```

**Explanation:** Compares concurrent employee and department-manager pay.

### 72. Find employees whose current pay exceeds their manager's pay by at least 20%.

**SQL answer**

```sql
SELECT de.employee_id,de.department_id,s.amount,ms.amount AS manager_pay
FROM department_employee de JOIN salary s USING(employee_id)
JOIN department_manager m ON m.department_id=de.department_id JOIN salary ms ON ms.employee_id=m.employee_id
WHERE de.employee_id<>m.employee_id AND current_date>=de.from_date AND current_date<de.to_date
AND current_date>=m.from_date AND current_date<m.to_date AND current_date>=s.from_date AND current_date<s.to_date
AND current_date>=ms.from_date AND current_date<ms.to_date AND s.amount>=1.2*ms.amount;
```

**Explanation:** Applies a relative pay threshold to concurrent records.

### 73. Find department salary growth attributable to continuing employees between two snapshots (2000 and 2001 year end).

**SQL answer**

```sql
WITH x AS (
 SELECT de.employee_id,de.department_id,s.amount FROM department_employee de JOIN salary s USING(employee_id)
 WHERE date '2000-12-31'>=de.from_date AND date '2000-12-31'<de.to_date
 AND date '2000-12-31'>=s.from_date AND date '2000-12-31'<s.to_date
), y AS (
 SELECT de.employee_id,de.department_id,s.amount FROM department_employee de JOIN salary s USING(employee_id)
 WHERE date '2001-12-31'>=de.from_date AND date '2001-12-31'<de.to_date
 AND date '2001-12-31'>=s.from_date AND date '2001-12-31'<s.to_date
) SELECT x.department_id,count(*) AS continuing,sum(y.amount-x.amount) AS pay_change
FROM x JOIN y USING(employee_id,department_id) GROUP BY x.department_id;
```

**Explanation:** Isolates pay changes for employees in the same department at both dates.

### 74. Find hires by cohort who transferred departments within three years.

**SQL answer**

```sql
WITH x AS (
 SELECT e.id,extract(year FROM e.hire_date) AS cohort,
 min(de.from_date) AS first_transfer
 FROM employee e JOIN department_employee de ON de.employee_id=e.id
 WHERE EXISTS(SELECT 1 FROM department_employee p WHERE p.employee_id=e.id
 AND p.from_date<de.from_date AND p.department_id<>de.department_id)
 GROUP BY e.id,extract(year FROM e.hire_date)
) SELECT x.cohort,count(*) AS transfers_within_3y FROM x JOIN employee e ON e.id=x.id
WHERE x.first_transfer<e.hire_date+interval '3 years' GROUP BY x.cohort ORDER BY 1;
```

**Explanation:** Counts first observed transfer by hire cohort.

### 75. Find the median time to first title change by hire year.

**SQL answer**

```sql
WITH x AS (
 SELECT employee_id,title,from_date,lag(title) OVER(PARTITION BY employee_id ORDER BY from_date,title) AS prev FROM title
), y AS (SELECT employee_id,min(from_date) AS first_change FROM x WHERE title<>prev GROUP BY employee_id)
SELECT extract(year FROM e.hire_date) AS cohort,
 percentile_cont(0.5) WITHIN GROUP(ORDER BY y.first_change-e.hire_date) AS median_days
FROM y JOIN employee e ON e.id=y.employee_id GROUP BY 1 ORDER BY 1;
```

**Explanation:** Median is among employees with an observed title change only.

### 76. Find the percentage of hires with a title change within five years, by hire year.

**SQL answer**

```sql
WITH x AS (
 SELECT employee_id,title,from_date,lag(title) OVER(PARTITION BY employee_id ORDER BY from_date,title) AS prev FROM title
), y AS (SELECT employee_id,min(from_date) AS change_dt FROM x WHERE title<>prev GROUP BY employee_id)
SELECT extract(year FROM e.hire_date) AS cohort,count(*) AS hires,
 100.0*count(*) FILTER(WHERE y.change_dt<e.hire_date+interval '5 years')/count(*) AS pct
FROM employee e LEFT JOIN y ON y.employee_id=e.id
WHERE e.hire_date<=current_date-interval '5 years' GROUP BY 1 ORDER BY 1;
```

**Explanation:** Uses all eligible hires as denominator; missing histories count as no observed change.

### 77. Find employees who changed title and department on the same day.

**SQL answer**

```sql
WITH t AS (
 SELECT *,lag(title) OVER(PARTITION BY employee_id ORDER BY from_date,title) AS prev FROM title
), d AS (
 SELECT *,lag(department_id) OVER(PARTITION BY employee_id ORDER BY from_date,department_id) AS prev FROM department_employee
) SELECT t.employee_id,t.from_date,t.title,d.department_id FROM t JOIN d
 ON t.employee_id=d.employee_id AND t.from_date=d.from_date
WHERE t.title<>t.prev AND d.department_id<>d.prev;
```

**Explanation:** Aligns changes in two independent histories.

### 78. Find employees with a salary raise but no title change on that date.

**SQL answer**

```sql
WITH x AS (
 SELECT *,lag(amount) OVER(PARTITION BY employee_id ORDER BY from_date) AS prev FROM salary
) SELECT x.employee_id,x.from_date,x.prev,x.amount FROM x
WHERE x.amount>x.prev AND NOT EXISTS (
 SELECT 1 FROM title t WHERE t.employee_id=x.employee_id AND t.from_date=x.from_date);
```

**Explanation:** Excludes any title record starting on the raise date.

### 79. Find employees with title changes but no salary record starting that day.

**SQL answer**

```sql
WITH x AS (
 SELECT *,lag(title) OVER(PARTITION BY employee_id ORDER BY from_date,title) AS prev FROM title
) SELECT x.employee_id,x.from_date,x.prev,x.title FROM x WHERE x.title<>x.prev
AND NOT EXISTS(SELECT 1 FROM salary s WHERE s.employee_id=x.employee_id AND s.from_date=x.from_date);
```

**Explanation:** Identifies title changes without a same-day salary record.

### 80. Find employees who were department managers before their first observed title change.

**SQL answer**

```sql
WITH x AS (
 SELECT employee_id,title,from_date,lag(title) OVER(PARTITION BY employee_id ORDER BY from_date,title) AS prev FROM title
), y AS (SELECT employee_id,min(from_date) AS change_dt FROM x WHERE title<>prev GROUP BY employee_id)
SELECT DISTINCT m.employee_id,y.change_dt FROM department_manager m JOIN y USING(employee_id)
WHERE m.from_date<y.change_dt;
```

**Explanation:** Compares first management start with first observed title change.

### 81. Find the share of current payroll by title within each department.

**SQL answer**

```sql
WITH x AS (
 SELECT de.department_id,t.title,sum(s.amount) AS payroll FROM department_employee de
 JOIN salary s USING(employee_id) JOIN title t USING(employee_id)
 WHERE current_date>=de.from_date AND current_date<de.to_date
 AND current_date>=s.from_date AND current_date<s.to_date
 AND current_date>=t.from_date AND (t.to_date IS NULL OR current_date<t.to_date)
 GROUP BY de.department_id,t.title
) SELECT *,100.0*payroll/nullif(sum(payroll) OVER(PARTITION BY department_id),0) AS pct FROM x;
```

**Explanation:** Divides title payroll by department payroll among matched title records; overlapping titles can double-count.

### 82. Find each department's largest hiring cohort.

**SQL answer**

```sql
WITH x AS (
 SELECT de.department_id,extract(year FROM e.hire_date) AS hire_year,count(DISTINCT e.id) AS n
 FROM employee e JOIN department_employee de ON de.employee_id=e.id
 AND e.hire_date>=de.from_date AND e.hire_date<de.to_date GROUP BY 1,2
), y AS (SELECT *,dense_rank() OVER(PARTITION BY department_id ORDER BY n DESC) AS r FROM x)
SELECT * FROM y WHERE r=1;
```

**Explanation:** Assigns hires to their department at hire and ranks cohorts.

### 83. Find the median employee tenure by current department.

**SQL answer**

```sql
SELECT de.department_id,percentile_cont(0.5) WITHIN GROUP(ORDER BY current_date-e.hire_date) AS median_days
FROM department_employee de JOIN employee e ON e.id=de.employee_id
WHERE current_date>=de.from_date AND current_date<de.to_date GROUP BY de.department_id;
```

**Explanation:** Measures tenure from hire to today for current assignments.

### 84. Find employees whose latest salary is below their historical average salary.

**SQL answer**

```sql
WITH x AS (
 SELECT *,avg(amount) OVER(PARTITION BY employee_id) AS avg_pay,
 row_number() OVER(PARTITION BY employee_id ORDER BY from_date DESC) AS rn FROM salary
) SELECT employee_id,amount,avg_pay FROM x WHERE rn=1 AND amount<avg_pay;
```

**Explanation:** Compares latest pay with an unweighted average of recorded salary levels.

### 85. Find the longest gap between salary increases for each employee.

**SQL answer**

```sql
WITH x AS (
 SELECT *,lag(amount) OVER(PARTITION BY employee_id ORDER BY from_date) AS prev FROM salary
), y AS (SELECT employee_id,from_date,lag(from_date) OVER(PARTITION BY employee_id ORDER BY from_date) AS prev_raise
 FROM x WHERE amount>prev)
SELECT employee_id,max(from_date-prev_raise) AS max_days FROM y WHERE prev_raise IS NOT NULL GROUP BY employee_id;
```

**Explanation:** Measures elapsed days between observed raises.

### 86. Find the salary effective on each employee's fifth anniversary.

**SQL answer**

```sql
SELECT e.id,e.hire_date,s.amount FROM employee e JOIN salary s ON s.employee_id=e.id
 AND (e.hire_date+interval '5 years')::date>=s.from_date
 AND (e.hire_date+interval '5 years')::date<s.to_date;
```

**Explanation:** Uses a date-based temporal join at the anniversary.

### 87. Find salary growth from hire to the fifth anniversary.

**SQL answer**

```sql
SELECT e.id,a.amount AS hire_pay,b.amount AS year5_pay,
 round(100.0*(b.amount-a.amount)/nullif(a.amount,0),2) AS growth_pct
FROM employee e JOIN salary a ON a.employee_id=e.id AND e.hire_date>=a.from_date AND e.hire_date<a.to_date
JOIN salary b ON b.employee_id=e.id AND (e.hire_date+interval '5 years')::date>=b.from_date
 AND (e.hire_date+interval '5 years')::date<b.to_date;
```

**Explanation:** Compares pay at two fixed career milestones.

### 88. Find employees with at least two department changes and three title changes.

**SQL answer**

```sql
WITH d AS (
 SELECT employee_id,count(*) AS n FROM department_employee GROUP BY employee_id HAVING count(*)>=3
), t AS (
 SELECT employee_id,title,lag(title) OVER(PARTITION BY employee_id ORDER BY from_date,title) AS prev FROM title
), z AS (SELECT employee_id,count(*) AS n FROM t WHERE title<>prev GROUP BY employee_id HAVING count(*)>=3)
SELECT d.employee_id,d.n-1 AS department_changes,z.n AS title_changes FROM d JOIN z USING(employee_id);
```

**Explanation:** Combines department assignment counts and actual title label changes.

### 89. Find departments where more than half of current employees have changed title at least once.

**SQL answer**

```sql
WITH t AS (
 SELECT employee_id FROM title GROUP BY employee_id HAVING count(DISTINCT title)>1
), x AS (
 SELECT de.department_id,count(*) AS n,count(t.employee_id) AS changed
 FROM department_employee de LEFT JOIN t USING(employee_id)
 WHERE current_date>=de.from_date AND current_date<de.to_date GROUP BY de.department_id
) SELECT *,100.0*changed/nullif(n,0) AS pct FROM x WHERE changed>n*0.5;
```

**Explanation:** Measures historical title changes among current assignments.

### 90. Find the longest continuous department coverage per employee, merging adjacent or overlapping intervals.

**SQL answer**

```sql
WITH x AS (
 SELECT *,max(to_date) OVER(PARTITION BY employee_id ORDER BY from_date,to_date,department_id
 ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING) AS prev_end FROM department_employee
), y AS (
 SELECT *,sum(CASE WHEN prev_end IS NULL OR from_date>prev_end THEN 1 ELSE 0 END)
 OVER(PARTITION BY employee_id ORDER BY from_date,to_date,department_id) AS grp FROM x
), z AS (
 SELECT employee_id,grp,min(from_date) AS start_dt,max(to_date) AS end_dt FROM y GROUP BY 1,2
), r AS (SELECT *,row_number() OVER(PARTITION BY employee_id ORDER BY end_dt-start_dt DESC,start_dt) AS rn FROM z)
SELECT employee_id,start_dt,end_dt,end_dt-start_dt AS days FROM r WHERE rn=1;
```

**Explanation:** Gaps-and-islands using running maximum merges coverage across departments.

### 91. Find employees with no salary increase in any observed year after 1995.

**SQL answer**

```sql
WITH x AS (
 SELECT *,lag(amount) OVER(PARTITION BY employee_id ORDER BY from_date) AS prev FROM salary
) SELECT employee_id FROM x GROUP BY employee_id
HAVING count(*) FILTER(WHERE from_date>=date '1996-01-01')>0
AND count(*) FILTER(WHERE from_date>=date '1996-01-01' AND amount>prev)=0;
```

**Explanation:** Requires a post-1995 salary record but no observed raise after 1995.

### 92. Find department-level salary budget concentration using the Herfindahl index of employee pay shares.

**SQL answer**

```sql
WITH x AS (
 SELECT de.department_id,de.employee_id,s.amount,
 sum(s.amount) OVER(PARTITION BY de.department_id) AS total
 FROM department_employee de JOIN salary s USING(employee_id)
 WHERE current_date>=de.from_date AND current_date<de.to_date AND current_date>=s.from_date AND current_date<s.to_date
) SELECT department_id,sum(power(amount::numeric/nullif(total,0),2)) AS pay_hhi
FROM x GROUP BY department_id ORDER BY pay_hhi DESC;
```

**Explanation:** Sums squared employee payroll shares; higher values indicate concentration.

### 93. Find department headcount inflows and outflows by year from assignment boundaries.

**SQL answer**

```sql
WITH events AS (
 SELECT department_id,from_date AS dt,1 AS inflow,0 AS outflow FROM department_employee
 UNION ALL SELECT department_id,to_date,0,1 FROM department_employee WHERE to_date<date '9999-01-01'
) SELECT department_id,extract(year FROM dt) AS yr,sum(inflow) AS starts,sum(outflow) AS ends,
 sum(inflow-outflow) AS net FROM events GROUP BY 1,2 ORDER BY 1,2;
```

**Explanation:** Counts assignment starts and ends, not necessarily hires and exits.

### 94. Find the highest salary earned by each employee while holding each title.

**SQL answer**

```sql
SELECT s.employee_id,t.title,max(s.amount) AS max_pay
FROM salary s JOIN title t ON t.employee_id=s.employee_id
 AND s.from_date<coalesce(t.to_date,date '9999-12-31') AND t.from_date<s.to_date
GROUP BY s.employee_id,t.title;
```

**Explanation:** Intersects salary and title intervals before taking the maximum.

### 95. Find the average salary paid per day of recorded salary coverage per employee.

**SQL answer**

```sql
SELECT employee_id,sum(amount::numeric*(to_date-from_date))/nullif(sum(to_date-from_date),0) AS weighted_pay
FROM salary WHERE to_date<date '9999-01-01' AND to_date>from_date GROUP BY employee_id;
```

**Explanation:** Weights salary levels by interval duration, excluding open-ended records.

### 96. Find department payroll for calendar year 2000, prorated by days of overlap.

**SQL answer**

```sql
SELECT de.department_id,sum(s.amount::numeric*
 (least(de.to_date,s.to_date,date '2001-01-01')-greatest(de.from_date,s.from_date,date '2000-01-01'))/366) AS prorated_pay
FROM department_employee de JOIN salary s USING(employee_id)
WHERE greatest(de.from_date,s.from_date,date '2000-01-01')<least(de.to_date,s.to_date,date '2001-01-01')
GROUP BY de.department_id;
```

**Explanation:** Assumes salary amount is annual pay and prorates over the leap year; overlaps can double-count.

### 97. Find the longest interval where an employee had the same title and department.

**SQL answer**

```sql
WITH x AS (
 SELECT de.employee_id,de.department_id,t.title,greatest(de.from_date,t.from_date) AS start_dt,
 least(de.to_date,coalesce(t.to_date,date '9999-12-31')) AS end_dt
 FROM department_employee de JOIN title t USING(employee_id)
 WHERE de.from_date<coalesce(t.to_date,date '9999-12-31') AND t.from_date<de.to_date
), r AS (SELECT *,row_number() OVER(PARTITION BY employee_id ORDER BY end_dt-start_dt DESC,start_dt,department_id,title) AS rn FROM x)
SELECT * FROM r WHERE rn=1;
```

**Explanation:** Ranks individual intersections; adjacent same-title intervals are not merged.

### 98. Find the most recent salary as of 2000-01-01 for each employee, including employees without coverage.

**SQL answer**

```sql
SELECT e.id,s.amount FROM employee e LEFT JOIN LATERAL (
 SELECT amount FROM salary s WHERE s.employee_id=e.id AND date '2000-01-01'>=s.from_date
 AND date '2000-01-01'<s.to_date ORDER BY s.from_date DESC LIMIT 1
) s ON true;
```

**Explanation:** LATERAL performs an as-of lookup and preserves unmatched employees.

### 99. Find the first date each employee reached their personal maximum salary.

**SQL answer**

```sql
WITH x AS (SELECT employee_id,max(amount) AS max_pay FROM salary GROUP BY employee_id)
SELECT x.employee_id,x.max_pay,min(s.from_date) AS first_reached
FROM x JOIN salary s ON s.employee_id=x.employee_id AND s.amount=x.max_pay GROUP BY x.employee_id,x.max_pay;
```

**Explanation:** Finds the earliest occurrence of the maximum recorded pay.

### 100. Find employees whose pay rose faster than their department peers between consecutive salary records.

**SQL answer**

```sql
WITH x AS (
 SELECT *,lag(amount) OVER(PARTITION BY employee_id ORDER BY from_date) AS prev FROM salary
), y AS (
 SELECT x.employee_id,x.from_date,de.department_id,100.0*(x.amount-x.prev)/nullif(x.prev,0) AS pct
 FROM x JOIN department_employee de ON de.employee_id=x.employee_id AND x.from_date>=de.from_date AND x.from_date<de.to_date
 WHERE x.prev IS NOT NULL
), z AS (
 SELECT *,avg(pct) OVER(PARTITION BY department_id,extract(year FROM from_date)) AS peer_avg
 FROM y
) SELECT * FROM z WHERE pct>peer_avg;
```

**Explanation:** Compares raises with department-year mean changes, including the employee in the mean.

