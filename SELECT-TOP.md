# SQL:
***
### Oracle :
                  SELECT colum1,column2
                         FROM table_name
                         WHERE ROWNUM <= 20; 
### MySQL, PostgreSQL :
                  SELECT colum1,column2
                         FROM table_name
                         LIMIT 20; 
### SQL Server / MS Access :
                  SELECT TOP 20 colum1,column2
                         FROM table_name;

# LINQ
***
      var top = (from q in gataList
           orderby q.Key descending
           select q).Take(20);
