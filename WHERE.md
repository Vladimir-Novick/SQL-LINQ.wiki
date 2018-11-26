# SQL
***
         SELECT sname, city
                   FROM Customers
                   WHERE city = 'London';

         SELECT *
              FROM emp
              WHERE deptno = 10
                   OR comm IS NOT NUL
                   OR sal <= 2000 AND deptno=20




[top:](https://github.com/Vladimir-Novick/SQL-LINQ/wiki/SELECT-TOP)

        SELECT top 3 FirstName, LastName
        FROM Customers
        WHERE city = 'London';

**<> ,= , AND , OR , >= , <= , < , > , NOT**

        SELECT FirstName, LastName
        FROM Customers
        WHERE city <> 'London'
            AND ( cid = 20 OR cid = 30 );
            

**Where - comparing columns:**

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