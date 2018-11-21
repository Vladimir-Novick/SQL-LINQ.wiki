# SQL
***
        SELECT •
              FROM Customers
              WHERE city IS NULL;
  NOT NULL

        SELECT •
              FROM Customers
              WHERE NOT city IS NULL;
# LINQ
***
      var v = from i in dataList
         where i.facturable == null 
         select i;

      var v = dataList.Where(x => x.facturable == null )
         

 NOT NULL

      var v = from i in dataList
         where i.facturable != null 
         select i;

      var v = dataList.Where(x => x.facturable != null )