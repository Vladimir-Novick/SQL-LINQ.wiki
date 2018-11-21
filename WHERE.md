# SQL
***
         SELECT sname, city
                   FROM Salespeople
                   WHERE city = 'London';

# LINQ

        IEnumerable<int> numsLessThanFour = nums
                            .Where(i => i < 4)
                            .OrderBy(i => i);

        Enumerable finalEnumerable = enumerable
                  .Where(lX1)
                  .Where(lX2)
                  .Where(lX3);

        IEnumerable<string> sequence = from n in names
                  where n.Length < 6
        select n;

        IEnumerable<string> sequence =
                presidents.Where((p, i) => (i & 1) == 1);