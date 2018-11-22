# SQL
***
FULL JOIN and FULL OUTER JOIN are the same.

           SELECT ProductSubcategoryName, ProductCategoryName
                  FROM ProductSubcategory as S
           FULL OUTER JOIN ProductCategory as C
                  ON S.ProductCategoryKey = C.ProductCategoryKey
           SELECT ProductSubcategoryName, ProductCategoryName
                  FROM ProductSubcategory as S
                  FULL JOIN ProductCategory as C
           ON S.ProductCategoryKey = C.ProductCategoryKey;

![FULL OUTER JOIN](https://github.com/Vladimir-Novick/SQL-LINQ/blob/master/full_join.png)

#  LINQ

         var leftOuterJoin = from first in firstNames
                        join last in lastNames
                        on first.ID equals last.ID
                        into temp
                        from last in temp.DefaultIfEmpty(
                                   new { first.ID, Name = default(string) }
                                 )
                        select new
                        {
                            first.ID,
                            FirstName = first.Name,
                            LastName = last.Name,
                        };
         var rightOuterJoin = from last in lastNames
                         join first in firstNames
                         on last.ID equals first.ID
                         into temp
                         from first in temp.DefaultIfEmpty(
                                  new { last.ID, Name = default(string) }
                             )
                            select new
                            {
                              last.ID,
                              FirstName = first.Name,
                              LastName = last.Name,
                        };
        var fullOuterJoin = leftOuterJoin.Union(rightOuterJoin);