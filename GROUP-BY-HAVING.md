SELECT column_1, column_2, … column_n, aggregate_function(expression), constant
FROM tables
WHERE predicates
GROUP BY column_1, column_2, … column_n
HAVING condition_1 … condition_n;

描述
有一个员工表employees简况如下:


有一个薪水表salaries简况如下:


请你查找在职员工自入职以来的薪水涨幅情况，给出在职员工编号emp_no以及其对应的薪水涨幅growth，并按照growth进行升序，以上例子输出为
（注: to_date为薪资调整某个结束日期，或者为离职日期，to_date='9999-01-01'时，表示依然在职，无后续调整记录）

select a.emp_no,(b.salary - a.salary) growth
from

(select e.emp_no,s.salary
from employees e, salaries s 
where e.hire_date = s.from_date and e.emp_no = s.emp_no) a

inner join

(select e.emp_no,s.salary
from employees e, salaries s 
where to_date = '9999-01-01' and e.emp_no = s.emp_no) b

on 

a.emp_no = b.emp_no
order by growth