# **SQL**
***


          SELECT ename, job, sal
                 FROM emp ;

          SELECT •
                 FROM emp;

          SELECT snum, sname, city, comm • 100
                 FROM Salespeople;

[cross join](https://github.com/Vladimir-Novick/SQL-LINQ/wiki/Cross-Join)

          SELECT a.cnum, b.cnum, c.cnum
                 FROM Customers а, Customers b,Customers c
                 WHERE a.rating = 100
                 AND b.rating = 200
                 AND с.rating = 300;



[ORDER BY](https://github.com/Vladimir-Novick/SQL-LINQ/wiki/ORDER-BY)

          SELECT ename, job, sal
                 FROM emp 
                 ORDER BY name;

          SELECT ename, job, sal
                 FROM emp 
                 ORDER BY name DESC;

[WHERE](https://github.com/Vladimir-Novick/SQL-LINQ/wiki/WHERE)

          SELECT ename, sal, dname, loc 
                 FROM emp, dept 
                 WHERE emp.deptno = dept.deptno AND sal >= 3000;
NOT

          SELECT ename, sal, dname, loc 
                 FROM emp, dept 
                 WHERE NOT( emp.deptno = dept.deptno AND sal >= 3000 );

### BETWEEN

          SELECT ename, job, grade, sal 
          FROM emp, salgrade 
          WHERE sal 
          BETWEEN 100 AND 200 

**Adding Strings:**

 MS SQL Server:

            select firstname + ', ' + lastname as [Full Name] 
                  from customer;

  Oracle, PostgreSQL 

            select firstname || ', ' || lastname  [Full Name] 
                  from customer;

MySQL:

             select concat(ename, ' WORKS AS A ',job) as msg
                   from
                   where deptno=10;


# LINQ :
***

          var items = from s in greetings
                           where s.EndsWith("LINQ")
                           select s;

        IEnumerable<myClass> query = from c in dataList
                            select c; 

        int[] nums = numbers.Select(s => Int32.Parse(s)).OrderBy(s => s).ToArray();

OfType :

        IEnumerable<string> names = arrayList.OfType<string>().Where(n => n.Length < 7);

### Query a SQL Server Database 

      var custs = from c in db.Customers
                  where c.CityID == 100
                  select c;


### Sort:

              var query = from word in words  
                            orderby word.Length  
                            select word; 

              var query = from s in studentList
                             orderby s.StudentName, s.Age 
                             select new { s.StudentName, s.Age };
							
							
                var query = from word in words  
                            orderby word.Length, word.Substring(0, 1) descending  
                            select word;  

               var query = dataList.OrderBy(s => s.Key);

               var query = dataList.OrderByDescending(s => s.Key);

               var query = dataList.OrderBy(s => s.Key).ThenBy(s => s.Name);

               var query = dataList.OrderBy(s => s.Key).ThenByDescending(s => s.Name);

### Filter ( where ):

                 IEnumerable<string> query = from word in words  
                            where word.Length == 3  
                            select word;  

                  var studentNames = studentList.Where(s => s.Age > 18)
                              .Where(s => s.StandardID > 0)
                              .Select(s => s.StudentName);

                  var teenStudentsName = from s in studentList
                                  where s.age > 12 && s.age < 20
                                  select new { StudentName = s.StudentName };

                   var filteredResult = from s in studentList
                                        where s.Age > 12
                                        where s.Age < 20
                                        select s;

                   var filteredResult = studentList
                                       .Where(s => s.Age > 12)
                                       .Where(s => s.Age < 20);

### Projection:

                  var query = from word in words  
                              select word.Substring(0, 1);  

                  var query = from s in studentList
                              select new { s.StudentName, s.Age };

### SelectMany

                 var query = from phrase in phrases  
                            from word in phrase.Split(' ')  
                            select word;  

                 IEnumerable<string> query2 = bouquets.SelectMany(bq => bq.Flowers); 

### XML

            var customerList = (
                from e in XDocument.Load("customers.xml").
                          Root.Elements("customer")
                select new Customer
                {
                    CustomerID = (string)e.Element("id"),
                    CompanyName = (string)e.Element("name"),
                    Phone = (string)e.Element("phone"),
                    Fax = (string)e.Element("fax")
                };


        var customerList = (
                from e in XDocument.Load("customers.xml").
                          Root.Elements("customer")
                select new Customer
                {
                    CustomerID = (string)e.Element("id"),
                    CompanyName = (string)e.Element("name"),
                    Orders = (
                        from o in e.Elements("orders").Elements("order")
                        select new Order
                        {
                            OrderID = (int)o.Element("id"),
                            OrderDate = (DateTime)o.Element("orderdate"),
                            Total = (decimal)o.Element("total")
                        })
                        .ToArray()
                }
                ).ToList();
             
### AsParallel

     var query = from item in studentList.AsParallel()
              where Age  > 42
              select item;

      var query = studentList.AsParallel
                                       .Where(s => s.Age > 12)
                                       .Where(s => s.Age < 20);


### WithDegreeOfParallelism

set max threads count

       var query = from item in studentList.AsParallel().WithDegreeOfParallelism(2)
            where Age  > 42
            select item;





