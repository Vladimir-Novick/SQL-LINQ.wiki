# SQL

           SELECT sal FROM tel_aviv 
                      WHERE ename = ‘Ze’ev’ 
                      UNION 
                         SELECT sal FROM Ashqelon 
                                    WHERE ename = ‘Nat’ 
                      UNION 
                          SELECT sal FROM Rehovot 
                                     WHERE ename = ‘Oranit’);
### LINQ

              var result = dataList1.Union(dataList2);

               var data = DataList
                       .Select(x => new { x.date, x.total_usage_T1 })
                       .Union(dataList2.Select(x => new 
                        { x.date, x.total_usage_T2 }));

             IEnumerable<string> items = presidents.Take(5)
                             .Concat(presidents.Skip(5));

Performing Concatention with an Alternative to Using the Concat Operator

             IEnumerable<string> items = new[] {
                    presidents.Take(5),
                    presidents.Skip(5)
                   }
               .SelectMany(s => s);


