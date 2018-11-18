# SQL
***

### Microsoft SQL Server
***

 Skip first 10 rows 

        SELECT * FROM Table ORDER BY Key OFFSET 10 ROWS;

 Skip first 10 rows and get next 20 rows

       SELECT * FROM Table ORDER BY Key OFFSET 10 ROWS FETCH NEXT 20 ROWS ONLY;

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
              SELECT * FROM table WHERE searched LIMIT 20 OFFSET 10


# LINQ
***

        var query - dataList.Skip(10).Take(20);

        IEnumerable<int> lowerGrades =
                 grades.OrderByDescending(grade => grade)
                .SkipWhile(grade => grade >= 80);

