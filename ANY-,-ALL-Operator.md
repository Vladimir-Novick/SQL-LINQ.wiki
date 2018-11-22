# SQL
***
     SELECT * FROM Salespeople
            WHERE sname < ANY
                (SELECT cname
                   FROM Customers);

     SELECT ProductName 
           FROM Products
           WHERE ProductID = ANY
                 (SELECT ProductID
                         FROM OrderDetails
                         WHERE Quantity = 10);

     SELECT ProductName
          FROM Products
            WHERE ProductID = ALL 
                 (SELECT ProductID 
                       FROM OrderDetails 
                       WHERE Quantity = 10);

# LINQ
***
     bool r = array.Any(item => item > 3);
