# SQL
***
       SELECT Count(*) FROM Table1;

       SELECT ProductCategoryName, COUNT(ProductSubcategoryName) 
                 as [Count Subcategories]
             FROM ProductCategory as C
             INNER JOIN ProductSubcategory as S
                 ON C.ProductCategoryKey = S.ProductCategoryKey
             group by ProductCategoryName

return the count of the subcategories in each category

# LINQ
***
       int count = items.Where(x => x < 5).Count();

       int count = (from x in items where x < 5 select x).Count(); 

