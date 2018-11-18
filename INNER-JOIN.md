
# SQL:

        Select * FROM MainTable T
        INNER JOIN Add_table pm ON pm.Id=T.Id
![INNER JOIN](https://github.com/Vladimir-Novick/SQL-LINQ/blob/master/inner_join.png)
      
# LINQ: 

   Join is like inner join of SQL. 

     var query = from person in people
                join pet in pets on person equals pet.Owner
                select new { OwnerName = person.FirstName, PetName = pet.Name };

      var innerJoin = strList1.Join(strList2,
                       str1 => str1, 
                       str2 => str2, 
                      (str1, str2) => str1);

