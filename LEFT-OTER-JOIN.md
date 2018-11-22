# SQL
***
LEFT JOIN and LEFT OUTER JOIN are the same.

        SELECT OrderNumber, TotalAmount, FirstName, LastName, City, Country
              FROM Customer C LEFT JOIN [Order] O
              ON O.CustomerId = C.Id;

![LEFT JOIN](https://github.com/Vladimir-Novick/SQL-LINQ/blob/master/left_join1.png)


# LINQ
***

        var leftOuterJoin = from first in firstNames
                    join last in lastNames
                    on first.ID equals last.ID
                    into temp
                    from last in temp.DefaultIfEmpty(new { first.ID, Name = default(string) })
                    select new
                    {
                        first.ID,
                        FirstName = first.Name,
                        LastName = last.Name,
                    };