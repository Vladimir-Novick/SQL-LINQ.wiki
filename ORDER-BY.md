# SQL
****
             SELECT * FROM Customers
                     ORDER BY Country;

            SELECT * FROM Customers
                     ORDER BY Country DESC;

            SELECT * FROM Customers
                     ORDER BY Country ASC , City DESC;

            SELECT snum, odate, MAX(amt)
                     FROM Orders
                     GROUP ВУ snum, odate
                     ORDER ВУ snum;
 by column number:

                   SELECT sname, comm
                        FROM Salespeople
                        ORDER ВУ 2 DESC;

LINQ:
*****
             var items = from t in dataList
                         orderby t.Key 
                    select t;

             var items = from t in dataList
                         orderby t.Key descending
                    select t;

            var items = from t in dataList
                         orderby t.Key descending , t.Name
                    select t;

            var items = from t in dataList
                         orderby t.Key descending 
                         orderby  t.Name
                         select t;

              var items= dataList.Where(x => x.Key > 0)
                                .OrderBy(x => x.Key);

             var items= dataList.Where(x => x.Key > 0)
                                .OrderByDescending(x => x.Key);

              var query = dataList.OrderBy(s => s.Key).ThenBy(s => s.Name);

              var query = dataList.OrderBy(s => s.Key).ThenByDescending(s => s.Name);

with custom Comparer ( Interface IComparer<T> )

             IEnumerable<string> namesByVToCRatio = presidents
                       .OrderBy((s => s), my_customIComparerObject);