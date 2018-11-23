# SQL
***
HAVING like WHERE by GROUP BY

          SELECT deptno, MIN(sal), MAX(sal)
                   FROM emp 
                   WHERE job = ‘CLERK’ 
                   GROUP BY deptno 
                   HAVING MIN(sal) < 1000;

          SELECT snum, MAX(amt)
                  FROM Orders
                  GROUP ВУ snum
                  HAVING snum IN (1002, 1007)

with WHERE

          SELECT empid, YEAR(orderdate) AS orderyear, COUNT(*) AS numorders
               FROM Sales.Orders
               WHERE custid = 71
               GROUP BY empid, YEAR(orderdate)
               HAVING COUNT(*) > 1
               ORDER BY empid, orderyear;

 with subquery:

         SELECT odate, SUM (amt)
                FROM Orders a
                GROUP ВУ odate
                HAVING SUM (amt) >
                    (SELECT 2000.00 + МАХ(amt)
                     FROM Orders b
                         WHERE a.odate = b.odate
                );

# LINQ
***
           var duplicates =    from arc in arcs
                   group arc by new { arc.F1, arc.F2, arc.F3, arc.F4 }
                   into g
                   where g.Count() >= 2
                   select g;