
# SQL:

        Select * FROM MainTable T
        INNER JOIN Add_table pm ON pm.Id=T.Id
![INNER JOIN](https://github.com/Vladimir-Novick/SQL-LINQ/blob/master/inner_join.png)

3 tables:

        select ProductName, ProductSubcategoryName,
               ProductCategoryName 
               from Product as P 
               inner join ProductSubcategory as S
                 on P.ProductSubcategoryKey = S.ProductSubcategoryKey
               inner join ProductCategory as C
                 on S.ProductCategoryKey = C.ProductCategoryKey
      
# LINQ: 

   Join is like inner join of SQL. 

     var query = from person in people
                join pet in pets on person equals pet.Owner
                select new { OwnerName = person.FirstName, PetName = pet.Name };

      var innerJoin = strList1.Join(strList2,
                       str1 => str1, 
                       str2 => str2, 
                      (str1, str2) => str1);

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

