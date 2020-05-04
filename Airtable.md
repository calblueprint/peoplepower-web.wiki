TODO: 
- how we use certain tables, columns
- What cannot be deleted or things will break
- which columns correspond to what
- Running the airtable schema generator whenever the airtable schema changes

## Making Changes
In general, **no table should be deleted**. Deleting any table will cause the app to break, as the table depends on all tables in some capacity or another.

In general, **no column name should be changed and no column should be deleted**, as all columns are used by the app at some point to access information, and changing column names, case etc. would break things.
