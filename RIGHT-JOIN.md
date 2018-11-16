# SQL
***
          SELECT Orders.OrderID, Employees.LastName, Employees.FirstName
                FROM Orders
                RIGHT JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID;
# LINQ
***
          var RJoin = from proj in ListOfProject
                     join employee in ListOfEmployees
                            on proj.ProjectID equals employee.ProjectID into joinDeptEmp
                            from employee in joinDeptEmp.DefaultIfEmpty()
                            select new
                            {
                                EmployeeName = employee != null ? employee.Name : null,
                                ProjectName = proj.ProjectName
                            };
