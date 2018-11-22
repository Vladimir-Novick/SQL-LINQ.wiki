
# SQL:

        SELECT * FROM MainTable T
        INNER JOIN Add_table pm ON pm.Id=T.Id
![INNER JOIN](https://github.com/Vladimir-Novick/SQL-LINQ/blob/master/inner_join.png)

Joining Three Tables:

        SELECT ProductName, ProductSubcategoryName,
               ProductCategoryName 
               FROM Product as P 
               INNER JOIN ProductSubcategory AS S
                 ON P.ProductSubcategoryKey = S.ProductSubcategoryKey
               INNER JOIN ProductCategory AS C
                 ON S.ProductCategoryKey = C.ProductCategoryKey

JOIN operations in SQL Server are used to join two or more tables. However, JOIN operations cannot be used to join a table with the output of a table valued function in the Microsoft SQL Server ( T-SQL ).

APPLY, PIVOT, and UNPIVOT are not ANSI operators; rather, they are extensions specific to
T-SQL.

### T-SQL

      SELECT A.author_name, B.id, B.book_name, B.price
          FROM Author A
      CROSS APPLY fnGetPriceByID(A.Id) B

This is similar to the INNER JOIN operation
      
# LINQ: 

   Join is like inner join of SQL. 

     var query = from person in people
                join pet in pets on person equals pet.Owner
                select new { OwnerName = person.FirstName, PetName = pet.Name };


      var innerJoin = from s in studentList // outer sequence
                      join st in standardList //inner sequence 
                      on s.StandardID equals st.StandardID // key selector 
                      select new { // result selector 
                                    StudentName = s.StudentName, 
                                    StandardName = st.StandardName 
                                };

      var innerJoin = studentList.Join(// outer sequence 
                      standardList,  // inner sequence 
                      student => student.StudentID,    // outerKeySelector
                      standard => standard.StandardID,  // innerKeySelector
                      (student, standard) => new  // result selector
                                    {
                                        StudentName = student.StudentName,
                                        StandardName = standard.StandardName
                                    });

