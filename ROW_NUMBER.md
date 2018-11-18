# SQL
***

### Microsoft SQL SERVER 
***

ROW_NUMBER() function:

         SELECT SalesOrderID, OrderDate,  
             ROW_NUMBER() OVER (ORDER BY OrderDate) AS RowNumber  
             FROM Sales.SalesOrderHeader; 
### Oracle
***

ROWNUM standard virtual field

          SELECT colum1,column2
                     FROM table_name
                     WHERE ROWNUM <= 20;   

### PostgreSQL
***

   ROW_NUMBER() function:

        SELECT  product_id, product_name, group_id,
                 ROW_NUMBER () OVER (ORDER BY product_id) ROWNUM
        FROM
        products;

### MySQL 
***

There is no function like ROW_NUMBER() in MySQL, but the way around is like below:

             select 
                    @s:=@s+1 ROWNUM, 
                    tbl.* 
                    from my_table tbl, (select @s:=0) as s;

# LINQ
***

            var simpleRowNumber = dataList
                    .Select((x, index) => new
                    {
                        SequentialNumber = index + 1
                        ,DataObject= x                      
                    })