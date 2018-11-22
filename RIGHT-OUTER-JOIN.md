# SQL
***
RIGHT JOIN and RIGHT OUTER JOIN are the same.

          SELECT Orders.OrderID, Employees.LastName, Employees.FirstName
                FROM Orders
                RIGHT JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID;

![RIGHT JOIN](https://github.com/Vladimir-Novick/SQL-LINQ/blob/master/right_join.png)

# LINQ
***