# SQL
***
            SELECT DISTINCT City,Country  FROM CustomersName;

# LINQ
***
           var ccs = Customers.Select(c => new {
	    	              City = c.City,
		              Country = c.Country
	             }).AsEnumerable().Distinct();