# SQL and LINQ comparison

[SQL PL/SQL, SQL*Plus Reference ](https://github.com/Vladimir-Novick/SQL-LINQ/blob/master/oracle_ref.pdf) - My Russian Book ( Oracle 8i) 

[SQL](https://www.w3schools.com/sql/default.asp) is a standard language for storing, manipulating and retrieving data in databases.

[Language Integrated Query (LINQ)](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/) - is the name for a set of technologies based on the integration of query capabilities directly into the C# language 

### Fluent Syntax
             var query = names
                      .Where(n => n.Contains ("a"))
                      .OrderBy (n => n.Length)
                      .Select (n => n.ToUpper());

### Query Expression
              var query =
                       from n in names
                       where n.Contains ("a")
                       orderby n.Length
                       select n.ToUpper();


