# SQL
***
      SELECT * from Table1
            INTERSECT
      SELECT * from Table2

Intersect returns the common record from the two tables. It shows just
one copy of the record, not both of them

# LINQ
***
      var c = a.Intersect(b);

with custom comparer

      var c = a.Intersect(b,NameComparer);





