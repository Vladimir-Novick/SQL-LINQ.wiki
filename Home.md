# SQL and LINQ comparison

[SQL PL/SQL, SQL*Plus Reference ](https://github.com/Vladimir-Novick/SQL-LINQ/blob/master/oracle_ref.pdf) - My Russian Book ( Oracle 8i) 

[SQL](https://www.w3schools.com/sql/default.asp) is a standard language for storing, manipulating and retrieving data in databases.

[Language Integrated Query (LINQ)](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/) - is the name for a set of technologies based on the integration of query capabilities directly into the C# language 

# LINQ:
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

### Deferred Execution
              var query = numbers.Select (n => n * 10);

###  Mixed-Syntax Queries
             var first = (from n in names orderby n select n).First();

###  Subquery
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

###  Progressive Query Building
           var filtered = names.Where(n => n.Contains ("a"));
           var sorted= filtered.OrderBy (n => n);
           var query = sorted.Select (n => n.ToUpper());

###  Projection Strategies
            var query = from item in temp
                        where item.Vowelless.Length > 2
                        select item.Original;

###  with let keyword
           var query =  from n in names
            where n.Length > 3
            let u = n.ToUpper()
            where u.EndsWith ("Y")
            select u;
### Joining
           var query =
                from c in dataContext.Customers
                join p in dataContext.Purchases on c.ID equals p.CustomerID
                select new {c.Name ,p.Description };

### Joining on multiple keys

           var query =
              from x in customers
              join y in purchases  on new { K1 = x.Prop1, K2 = x.Prop2 }
                               equals new { K1 = y.Prop3, K2 = y.Prop4 }
              select new { x.Prop1,  x.Prop2 , y.description };

### Multiply Joining
           var query = 
               from c in customers
                     join p in purchases on c.ID equals p.CustomerID
                     join pi in purchaseItems on p.ID equals pi.PurchaseID
                     select new { c.Prop1,  p.Prop2 , pi.description };

### Joining in fluent syntax
            var query = customers.Join (
                           purchases,
                           c => c.ID,
                           p => p.CustomerID,
                           (c, p) => new
                           { c.Name, p.Description, p.Price }
                        );

### Flat outer joins
            var query = from c in customers
                        join p in purchases on c.ID 
                                      equals p.CustomerID 
                        into custPurchases
                        from cp in custPurchases.DefaultIfEmpty()
                        select new
                             {
                               CustName = c.Name,
                               Price = cp == null ? (decimal?) null : cp.Price
                             };

### GroupBy
            var query =
                    files.GroupBy (file => Path.GetExtension (file), 
                                   file => file.ToUpper())
                         .OrderBy (grouping => grouping.Key);

            var query =
                     from file in files
                     group file.ToUpper() by Path.GetExtension (file) 
                                into grouping
                     orderby grouping.Key
                     select grouping;

##  Interpreted Queries
There are two IQueryable<T> implementations in the .NET Framework and .NET CORE:
  * LINQ to SQL
  * Entity Framework (EF)

### LINQ to SQL
             var dataContext = new DataContext (ConnectionString);
                     var customers = 
                                      dataContext.GetTable<Customer>();

                     var query = from c in customers
                                 where c.Name.Contains ("a")
                                 orderby c.Name.Length
                                 select c.Name.ToUpper();

### LINQ to SQL :  Combining Interpreted and Local Queries 
                  var context = new DataContext (ConnectionString);
                  var customers = context.GetTable <Customer>();

                 var query = customers.Select (c => c.Name.ToUpper())
                                  .OrderBy (n => n)
                                  .Pair()
                                  .Select ((n, i) =>  i.ToString() + ") " + n);
### LINQ with EF 
           Regex wordCounter = new Regex (@"\b(\w|[-'])+\b");
           var dataContext = new ObjectContext (EntityConnectionString);       

           var query = dataContext.Articles
                     .Where (article => article.Topic == "customer")
                     .AsEnumerable()
                     .Where (article => 
                          wordCounter.Matches (article.Abstract).Count < 100);

###  Join in EF
         var dataContext = new ObjectContext (EntityConnectionString);  

         var query = 
               from c in dataContext.Customers
               join p in dataContext.Purchases on c.ID equals p.CustomerID
               select new { c.Name,  p.Description };




