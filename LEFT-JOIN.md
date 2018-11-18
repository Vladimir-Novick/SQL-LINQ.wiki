## SQL 

LEFT JOIN and LEFT OUTER JOIN are the same.


             SELECT Customers.CustomerName, Orders.OrderID
                    FROM Customers
                    LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID;
![LEFT JOIN](https://github.com/Vladimir-Novick/SQL-LINQ/blob/master/left_join1.png)

## LINQ

        var ret =   from lst1 in TXs
                 join lst2 in TYs on lst1.ID equals lst2.ID into yG
                 from y1 in yG.DefaultIfEmpty()
                 select new { X = lst1, Y =y1 }

         var leftOuterJoin = TableA
                 .GroupJoin(
                    TableB, 
                    a => a.Key,
                    b => b.Key,
                    (x, y) => new { TableA = x, TableA = y })
                 .SelectMany(
                     x => x.TableB.DefaultIfEmpty(),
                     (x, y) => new { TableA = x.TableA, TableB = y});