# SQL
***

       SELECT DISTINCT snum
           FROM Customers outer
           WHERE EXISTS
              (SELECT *
                 FROM Customers inner
                 WHERE inner.snum = outer.snum
                 AND inner.cnum <> outer.cnum
              );


               SELECT • FROM Salespeople first
                   WHERE EXISTS
                         (SELECT • FROM Customers second
                          WHERE first.snum = second.snum
                                AND 1 <
                               (SELECT COUNT(•)
                                     FROM Orders
                                     WHERE Orders.cnum = second.cnum
                               )
                          );

# LINQ
***

        bool bigSpender = dataList.Any (p => p.Price > 1000);

        var query = from c in Customers
                      where c.Purchases.Any (p => p.Price > 1000)
                      orderby c.Purchases.Sum (p => p.Price) descending
                      select c;