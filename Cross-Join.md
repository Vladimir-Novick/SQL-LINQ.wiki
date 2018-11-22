# SQL
***
The number of rows returned by a cross join is the multiplication of the numbers of
records in the tables.

       SELECT ProductSubcategoryName, ProductCategoryName
             FROM ProductSubcategory, ProductCategory

# LINQ
***
      var query = from Subcategory in ProductSubcategory
                  from Category    in ProductCategory
                  select new {Subcategory, Category};