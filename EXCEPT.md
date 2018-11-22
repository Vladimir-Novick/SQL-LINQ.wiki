# SQL
***
      SELECT * from Table1
           EXCEPT
      SELECT * from Table2

Except is showing all of the records from Table1 that do
not also appear in Table2

# LINQ
***
      var query = dataList1.Except(DataList2);

with custom comparer:

  var query = dataList1.Except(DataList2,NameComparer );
