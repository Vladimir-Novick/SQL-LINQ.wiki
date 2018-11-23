# SQL
***
          SELECT orderid, custid, val,
              CASE
                WHEN val < 1000.00
                   THEN 'Less than 1000'
                WHEN val BETWEEN 1000.00 AND 3000.00 
                   THEN 'Between 1000 and 3000'
                WHEN val > 3000.00
                  THEN 'More than 3000'
                  ELSE 'Unknown'
              END AS valuecategory
        FROM Sales.OrderValues;

# LINQ
***
         var query = from grade in sc.StudentGrade
             select new
             {
                 FirstName = student.FirstName,
                 LastName = student.LastName,
                 Grade = grade.Grade.Value >= 4 ? "A" :
                         grade.Grade.Value >= 3 ? "B" :
                         grade.Grade.Value >= 2 ? "C" :
                         grade.Grade.Value != null ? "D" : "-"
              }; 