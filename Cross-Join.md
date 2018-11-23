# SQL
***
The number of rows returned by a cross join is the multiplication of the numbers of
records in the tables.

       SELECT ProductSubcategoryName, ProductCategoryName
             FROM ProductSubcategory, ProductCategory

**with WHERE**

         SELECT a.cnum, b.cnum, c.cnum
                 FROM Customers а, Customers b,Customers c
                 WHERE a.rating = 100
                 AND b.rating = 200
                 AND с.rating = 300;

**like INNER JOIN**

        SELECT e.ename, d.loc
             FROM emp e, dept d
             WHERE e.deptno = d.deptno
                 and e.deptno = 10;


# LINQ
***
      var query = from Subcategory in ProductSubcategory
                  from Category    in ProductCategory
                  select new {Subcategory, Category};