# SQL
***
       SELECT job, sal
          FROM (select job, max(sal) sal
                 FROM emp
                 GROUP BY job) x;

[with ROW_NUMBER function](https://github.com/Vladimir-Novick/SQL-LINQ/wiki/ROW_NUMBER)

      SELECT col1, col2 
         FROM (
           SELECT col1, col2, ROW_NUMBER() OVER (ORDER BY ID) AS RowNum
           FROM MyTable
         ) AS t1
      WHERE t1.RowNum BETWEEN 10 AND 20;

[with IN operator](https://github.com/Vladimir-Novick/SQL-LINQ/wiki/IN-Operator)

      SELECT • FROM Customers outer
               WHERE 10/05/2017 IN
                 (SELECT odate
                       FROM Orders inner
                       WHERE outer.cnum = inner.cnum
                 );

      SELECT * FROM Salespeople
               WHERE city IN
                 (SELECT city
                   FROM Customers);



# LINQ
***

     var query =
	  from     n in names
	  where    n.Length ==
	    (from n2 in names
	     orderby n2.Length
	     select n2.Length).First( )
	  select n;