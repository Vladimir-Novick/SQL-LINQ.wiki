### SQL - GROUP BY : 
                 
                SELECT deptno, MIN(sal), MAX(sal)
                      FROM emp
                      WHERE job = ‘CLERK’ 
                      GROUP BY deptno;

[with INNER JOIN](https://github.com/Vladimir-Novick/SQL-LINQ/wiki/INNER-JOIN)

               SELECT ProductCategoryName, COUNT(ProductSubcategoryName)
                        as [Count Subcategories] 
               FROM ProductCategory as C
               INNER JOIN ProductSubcategory as S
                    on C.ProductCategoryKey = S.ProductCategoryKey
               WHERE ProductCategoryName <> 'Bikes'
               GROUP BY EnglishProductCategoryName

[with HAVING](https://github.com/Vladimir-Novick/SQL-LINQ/wiki/HAVING)

                SELECT deptno, MIN(sal), MAX(sal)
                       FROM emp 
                       WHERE job = ‘CLERK’ 
                       GROUP BY deptno 
                       HAVING MIN(sal) < 1000;


[Grouping on two Columns and INNER JOIN](https://github.com/Vladimir-Novick/SQL-LINQ/wiki/INNER-JOIN)

              SELECT ProductCategoryName, ProductSubcategoryName,
                        COUNT(EnglishProductName) as [CountOfProducts] 
                     FROM ProductCategory as C
                     INNER JOIN ProductSubcategory as S
                          ON C.ProductCategoryKey = S.ProductCategoryKey
                     INNER JOIN Product as P
                          ON S.ProductSubcategoryKey = P.ProductSubcategoryKey
                     GROUP BY ProductCategoryName, ProductSubcategoryName

# LINQ 

               var groups= from s in dataList
                              group s by s.StandardID into sg
                              orderby sg.Key 
                                    select new { sg.Key, sg };
Method syntax:

               var groups= dataList.GroupBy(s => s.Key);

ToLookup is the same as GroupBy; the only difference is GroupBy execution is deferred, whereas ToLookup execution is immediate.
ToLookup is only applicable in Method syntax. ToLookup is not supported in the query syntax.

               var lookupResult = dataList.ToLookup(s => s.Key);



              var groups= from s in dataList
                              where s.StandardID > 0
                              group s by s.StandardID into sg
                              orderby sg.Key 
                                    select new { sg.Key, sg };

              var list = dataList.GroupBy(s => s.Item1)
                                .Select(r => new ListForUser()
                                {
                                    UserId = r.Key,
                                    Songs = r.Select(t => t.Item2).ToList(),
                                });


### LINQ - GROUP BY and WHERE like HAVING:

              var groups= from s in dataList
                              where s.StandardID > 0
                              group s by s.StandardID into sg
                              where sg.Counts > 0
                              orderby sg.Key 
                                    select new { sg.Key, sg };

### LINQ - GROUP BY and WHERE: in Method syntax

               var groups= dataList.GroupBy(s => s.Key);

               var groups= dataList.Where(c => c.StandardID > 0 ).GroupBy(s => s.Key);

### GROUP JOIN

           var groupJoin = dataList.GroupJoin(keyList,  //inner sequence
                            std => std.StandardID, //outerKeySelector 
                            s => s.StandardID,     //innerKeySelector
                            (std, stGroup) => new // resultSelector 
                            {
                                groups= stGroup,
                                StandardID= std.StandardID
                            });



    





               

