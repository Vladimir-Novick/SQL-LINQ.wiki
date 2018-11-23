# SQL
***

**UNION** - this operation will allow you to join multiple datasets into one dataset and will remove any duplicates that exist. 

**UNION ALL** - this operation again allows you to join multiple datasets into one dataset, but it does not remove any duplicate rows. 

           SELECT firstName, lastName, createDate FROM Contacts
               UNION ALL
           SELECT firstName, lastName, getdate() FROM nonContacts;

# LINQ
***

           var query = (from x in db.Table1 select new {A = x.A, B = x.B})
                 .Concat( from y in db.Table2 select new {A = y.A, B = y.B} );