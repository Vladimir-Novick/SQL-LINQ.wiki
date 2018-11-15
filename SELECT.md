SQL

          SELECT ename, job, sal
                 FROM emp ;

          SELECT ename, job, sal
                 FROM emp 
                 ORDER BY name;


LINQ :

        IEnumerable<myClass> query = from c in dataList
                            select c; 

        var query = from c in dataList
                            orderby c.Key
                            select c; 

