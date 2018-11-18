# SQL
***
LEFT JOIN and LEFT OUTER JOIN are the same.

           SELECT Customers.CustomerName, Orders.OrderID
                  FROM Customers
                  LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID

![LEFT JOIN](https://github.com/Vladimir-Novick/SQL-LINQ/blob/master/left_join1.png)

# LINQ

           var query = from person in people
                        join pet in pets on person equals pet.Owner into gj
                        from subpet in gj.DefaultIfEmpty()
                         select new { person.FirstName,
                                       PetName = subpet?.Name ?? String.Empty };
