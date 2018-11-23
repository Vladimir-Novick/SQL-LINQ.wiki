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
                     ORDER BY odate;

 **by column number: ( MS SQL Server ) **

                   SELECT sname, comm
                        FROM Salespeople
                        ORDER ВУ 2 DESC;

**with subguery**

               select ename,sal,comm
                 from (
                     select ename,sal,comm,
                       case 
                         when comm is null 
                           then 0 
                           else 1 
                       end as is_null
                       from emp
                 ) x
                 order by is_null desc,comm

# LINQ:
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

**with custom Comparer ( Interface IComparer<T> )**

             IEnumerable<string> namesByVToCRatio = presidents
                       .OrderBy((s => s), my_customIComparerObject);