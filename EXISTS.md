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




# LINQ
***

        bool bigSpender = dataList.Any (p => p.Price > 1000);

        var query = from c in Customers
                      where c.Purchases.Any (p => p.Price > 1000)
                      orderby c.Purchases.Sum (p => p.Price) descending
                      select c;