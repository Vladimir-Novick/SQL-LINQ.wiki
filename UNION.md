# SQL

**UNION** - this operation will allow you to join multiple datasets into one dataset and will remove any duplicates that exist. 
Basically it is performing a DISTINCT operation across all columns in the result set.


**UNION ALL** - this operation again allows you to join multiple datasets into one dataset, but it does not remove any duplicate rows. Because this does not remove duplicate rows this process is faster, but if you don't want duplicate records you will need to use the UNION operator instead.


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



