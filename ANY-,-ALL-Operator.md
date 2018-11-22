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

       SELECT first_name, last_name, salary
          FROM employees
       WHERE salary < ALL
           (SELECT salary
               FROM employees
               WHERE department_id = 21);


# LINQ
***
     bool r = array.Any(item => item > 3);

     bool r = array.All(item => item > 3);

All and Any operator both check whether elements in a sequence satisfy a condition or not. 
Return True if sequence is blank

All operator is used to check whether all elements in a sequence satisfy given condition or not.
