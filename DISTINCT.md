# SQL
***
            SELECT DISTINCT City,Country  FROM CustomersName;

            SELECT COUNT(DISTINCT ProductSubcategoryKey) from Product;

# LINQ
***
           var ccs = Customers.Select(c => new {
	    	              City = c.City,
		              Country = c.Country
	             }).AsEnumerable().Distinct();

          List<Person> distinctPeople = allPeople
                    .GroupBy(p => new {p.PersonId, p.FavoriteColor} )
                    .Select(g => g.First())
                    .ToList();