# SQL
***
      SELECT * FROM Customers
             WHERE Country IN ('Germany', 'France', 'UK');

NOT IN

      SELECT * FROM Customers
             WHERE Country NOT IN ('Germany', 'France', 'UK');

[with subquery](https://github.com/Vladimir-Novick/SQL-LINQ/wiki/subquery)

      SELECT * FROM Customers
            WHERE Country IN (SELECT Country FROM Suppliers);

# LINQ
***
      var result = from x in source
            where idlist.Contains(x.Id)
            select x;


      var result = dataList.Where(x => keyList.Contains(x.Key));