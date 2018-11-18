# SQL
***

### Microsoft SQL Server
***

 Skip first 10 rows 

       SELECT * FROM Table ORDER BY Key OFFSET 10 ROWS;

 Skip first 10 rows and get next 20 rows

       SELECT * FROM Table ORDER BY Key OFFSET 10 ROWS FETCH NEXT 20 ROWS ONLY;

