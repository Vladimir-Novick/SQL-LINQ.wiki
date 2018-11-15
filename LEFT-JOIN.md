## SQL 
             SELECT Customers.CustomerName, Orders.OrderID
                    FROM Customers
                    LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID;

## LINQ

        var ret =   from lst1 in TXs
                 join lst2 in TYs on lst1.ID equals lst2.ID into yG
                 from y1 in yG.DefaultIfEmpty()
                 select new { X = lst1, Y =y1 }