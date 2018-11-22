# SQL
***
RIGHT JOIN and RIGHT OUTER JOIN are the same.

          SELECT Orders.OrderID, Employees.LastName, Employees.FirstName
                FROM Orders
                RIGHT JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID;

![RIGHT JOIN](https://github.com/Vladimir-Novick/SQL-LINQ/blob/master/right_join.png)

# LINQ
***

           var rightOuterJoin = from last in lastNames
                     join first in firstNames
                     on last.ID equals first.ID
                     into temp
                     from first in temp.DefaultIfEmpty(new { last.ID, Name = default(string) })
                        select new
                        {
                          last.ID,
                          FirstName = first.Name,
                          LastName = last.Name,
                    };