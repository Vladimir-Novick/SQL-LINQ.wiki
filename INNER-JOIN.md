
# SQL:

        Select * FROM MainTable T
        INNER JOIN Add_table pm ON pm.Id=T.Id
![INNER JOIN](https://github.com/Vladimir-Novick/SQL-LINQ/blob/master/inner_join.png)
      
# LINQ: 
   Join is like inner join of SQL. 

        var innerJoin = MainTable.Join(Add_table,
                                mainT => mainT.Id, // Primary Key
                                addT => addT.Id, // Foreign Key
                                (mainT, addT) => new { data = mainT, meta = addT });

        var innerJoin = TableA
                .Join(
                       TableB, 
                       a => a.Key,
                       b => b.Key,
                  (x, y) => x);

        var groupJoin = dataList.GroupJoin(keyList,  //inner sequence
                                std => std.StandardID, //outerKeySelector 
                                s => s.StandardID,     //innerKeySelector
                                (std, stGroup) => new // resultSelector 
                                {
                                    groups= stGroup,
                                    Name = std.StandardName
                                });


