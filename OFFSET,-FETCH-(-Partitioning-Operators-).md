# SQL
***

### Microsoft SQL Server
***

 Skip first 10 rows 

        SELECT * FROM Table ORDER BY Key OFFSET 10 ROWS;

 Skip first 10 rows and get next 20 rows

       SELECT * FROM Table ORDER BY Key OFFSET 10 ROWS FETCH NEXT 20 ROWS ONLY;


[Using ROW_NUMBER() function](https://github.com/Vladimir-Novick/SQL-LINQ/wiki/ROW_NUMBER)

      WITH OrderedOrders AS  
      (  
          SELECT SalesOrderID, OrderDate,  
          ROW_NUMBER() OVER (ORDER BY OrderDate) AS RowNumber  
          FROM Sales.SalesOrderHeader   
      )   
       SELECT SalesOrderID, OrderDate, RowNumber    
       FROM OrderedOrders   
       WHERE RowNumber BETWEEN 10 AND 20

With subquery:

      SELECT col1, col2 
      FROM (
         SELECT col1, col2, ROW_NUMBER() OVER (ORDER BY ID) AS RowNum
         FROM MyTable
      ) AS t1
      WHERE t1.RowNum BETWEEN 10 AND 20

### PostgreSQL
***

       SELECT *
           FROM table_expression
          LIMIT 20 OFFSET 10;

### Oracle
***

              SELECT colum1,column2
                     FROM table_name
                     WHERE ROWNUM >= 10 and ROWNUM < 30; 

### MySql
***
              SELECT * FROM table LIMIT 20 OFFSET 10


# LINQ
***

        var query - dataList.Skip(10).Take(20);

        var allButFirst4Numbers = numbers.Skip(4);

        var firstSmallNumbers = numbers.TakeWhile((n, index) => n >= index);

         var allButFirst3Numbers = numbers.SkipWhile(n => n % 3 != 0);

        IEnumerable<int> lowerGrades =
                 grades.OrderByDescending(grade => grade)
                .SkipWhile(grade => grade >= 80);

