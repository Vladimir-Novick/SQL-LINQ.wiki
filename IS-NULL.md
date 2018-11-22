# SQL
***
        SELECT •
              FROM Customers
              WHERE city IS NULL;
 IS NOT NULL

        SELECT •
              FROM Customers
              WHERE  city IS NOT NULL;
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