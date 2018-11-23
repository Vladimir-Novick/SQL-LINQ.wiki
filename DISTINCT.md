# SQL
***
            SELECT DISTINCT City,Country  FROM CustomersName;

            SELECT COUNT(DISTINCT ProductSubcategoryKey) from Product;

[With GROUP BY](https://github.com/Vladimir-Novick/SQL-LINQ/wiki/GROUP-BY)

            SELECT empid,YEAR(orderdate) AS orderyear,
                      COUNT(DISTINCT custid) AS numcusts
                 FROM Sales.Orders
                 GROUP BY empid, YEAR(orderdate);

# LINQ
***
           var ccs = Customers.Select(c => new {
	    	              City = c.City,
		              Country = c.Country
	             }).AsEnumerable().Distinct();

[With GROUP BY](https://github.com/Vladimir-Novick/SQL-LINQ/wiki/GROUP-BY)

          List<Person> distinctPeople = allPeople
                    .GroupBy(p => new {p.PersonId, p.FavoriteColor} )
                    .Select(g => g.First())
                    .ToList();