# SQL and LINQ comparison

[SQL PL/SQL, SQL*Plus Reference ](https://github.com/Vladimir-Novick/SQL-LINQ/blob/master/oracle_ref.pdf) - My Russian Book ( Oracle 8i) 

[SQL](https://www.w3schools.com/sql/default.asp) is a standard language for storing, manipulating and retrieving data in databases.

[Language Integrated Query (LINQ)](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/) - is the name for a set of technologies based on the integration of query capabilities directly into the C# language 

### LINQ: Fluent Syntax
             var query = names
                      .Where(n => n.Contains ("a"))
                      .OrderBy (n => n.Length)
                      .Select (n => n.ToUpper());

### LINQ: Query Expression
              var query =
                       from n in names
                       where n.Contains ("a")
                       orderby n.Length
                       select n.ToUpper();

### LINQ:  Mixed-Syntax Queries
             var first = (from n in names orderby n select n).First();

### LINQ: Subquery
            var query = names
                         .Where (n => n.Length == names.OrderBy (n2 => n2.Length)
                         .Select (n2 => n2.Length).First());

            var query =
                      from n in names
                      where n.Length ==
                            (from n2 in names 
                             orderby n2.Length 
                             select n2.Length).First()
                      select n;

### LINQ: Progressive Query Building
           var filtered = names.Where(n => n.Contains ("a"));
           var sorted= filtered.OrderBy (n => n);
           var query = sorted.Select (n => n.ToUpper());

### LINQ: Projection Strategies
            var query = from item in temp
                        where item.Vowelless.Length > 2
                        **select item.Original;**



