# SQL
***

      SELECT col1, col2 
         FROM (
           SELECT col1, col2, ROW_NUMBER() OVER (ORDER BY ID) AS RowNum
           FROM MyTable
         ) AS t1
      WHERE t1.RowNum BETWEEN 10 AND 20

     SELECT • FROM Orders
         WHERE snum =
               (SELECT DISTINCT snum
                      FROM Orders
                      WHERE cnum = 2017
               );

# LINQ
***

     var query =
	  from     n in names
	  where    n.Length ==
	    (from n2 in names
	     orderby n2.Length
	     select n2.Length).First( )
	  select n;