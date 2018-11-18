# SQL
***
LEFT JOIN and LEFT OUTER JOIN are the same.

           SELECT Customers.CustomerName, Orders.OrderID
                  FROM Customers
                  LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID

# LINQ

           var query = from person in people
                        join pet in pets on person equals pet.Owner into gj
                        from subpet in gj.DefaultIfEmpty()
                         select new { person.FirstName, PetName = subpet?.Name ?? String.Empty };
