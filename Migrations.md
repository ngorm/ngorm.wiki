NGORM offers auto migrations. `DB.Automigrate` handless creation of the database
table if the table doesn't exist yet. It also handles changes in the fields.

Bonus point , you can use `DB.AtomirateSQL` to see the SQL query that will be
executed without executing anything.

Given you have the following model

```go
type Foo struct {
	ID    int
	Stuff string
}
```
Will print

```sql
BEGIN TRANSACTION; 
	CREATE TABLE foos (id int,stuff string ) ;
COMMIT;
```
