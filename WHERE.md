# SQL
***
         SELECT sname, city
                   FROM Customers
                   WHERE city = 'London';
ERROR:

        SELECT orderid, YEAR(orderdate) AS orderyear
           FROM Sales.Orders
           WHERE orderyear > 2006;

            Msg 207, Level 16, State 1, Line 3
            Invalid column name 'orderyear'.
correction:

        SELECT orderid, YEAR(orderdate) AS orderyear
              FROM Sales.Orders
              WHERE YEAR(orderdate) > 2006;

[top:](https://github.com/Vladimir-Novick/SQL-LINQ/wiki/SELECT-TOP)

        SELECT top 3 FirstName, LastName
        FROM Customers
        WHERE city = 'London';

<> ,= , AND , OR , >= , <= , < , > , NOT

        SELECT FirstName, LastName
        FROM Customers
        WHERE city <> 'London'
            AND ( cid = 20 OR cid = 30 );
            

Where Comparing Columns:

        SELECT FirstName, LastName, orders, last
        FROM Customers
        WHERE orders > last;


# LINQ

        IEnumerable<int> numsLessThanFour = nums
                            .Where(i => i < 4)
                            .OrderBy(i => i);

        Enumerable finalEnumerable = enumerable
                  .Where(lX1)
                  .Where(lX2)
                  .Where(lX3);

        IEnumerable<string> sequence = from n in names
                  where n.Length < 6
        select n;

        IEnumerable<string> sequence =
                presidents.Where((p, i) => (i & 1) == 1);