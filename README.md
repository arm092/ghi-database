# arm092/database

Requires Ghi 1.0.0.

```sh
mojave add arm092/database https://github.com/arm092/ghi-database.git v0.1.1
```

Use Ghi and Mojave. Run `mojave install` and `ghi test -v .` from this checkout.
The SQLite test uses memory. Set GHI_MYSQL, GHI_POSTGRES and GHI_CLICKHOUSE
to disposable database DSNs to enable server tests. They create and drop temporary test tables.

```ghi
import arm092.database.Database
import arm092.database.Session
import context "go:context"

db := new Database("sqlite", ":memory:")
defer db.close()
ctx := context.Background()
db.ping(ctx)
s := db.session(ctx)
s.exec("CREATE TABLE items (id INTEGER, label TEXT)")
s.exec("INSERT INTO items VALUES (?, ?)", []any{1, "first"})
db.transaction(ctx, func(tx Session) {
    tx.table("items").where("id", 1).update("label", "updated")
})
var label string
s.row("SELECT label FROM items WHERE id = ?", []any{1}).Scan(&label)
rows := s.table("items").where("label", label).orderBy("id", true).limit(10, 0).fetch([]string{"id"})
defer rows.Close()
for rows.Next() {
    var id int64
    rows.Scan(&id)
}
rows.Err()
```

Choose sqlite (modernc file or :memory:), mysql (user:password@tcp(host:3306)/db),
postgres (pgx postgres:// URL) or clickhouse (clickhouse:// URL, native protocol).
Opening is lazy. getPool() exposes the underlying database/sql DB. SQLite defaults
to one connection. Close rows before issuing a second query on that connection.

raw(sql, args) returns *sql.Rows, row returns *sql.Row, exec returns sql.Result.
Supply trusted SQL and separate values. Raw SQL uses native placeholders
($1, $2 for PostgreSQL, ? for the other examples). No SQL rewriting or write
guards apply to raw SQL. Driver errors propagate as GoError.

Start each query with table(name). Builders are mutable and single-use.
where chains equality with AND and maps nil to IS NULL. Use simple identifiers.
insert(columns, values), update(column, value) and delete() execute immediately.
update and delete require filters and reject ordering or pagination.
transaction commits on normal return and rolls back on exceptions. Use only the
provided session inside the callback. MySQL DDL may implicitly commit.

For ClickHouse use Session.batch(table, columns, rows) with [][]any matching the
column types for buffered inserts. The batch uses the driver prepare/send protocol.
General transaction and builder update/delete raise DatabaseError on ClickHouse.
Use explicit SQL for engine-specific operations.

Requires Mojave 1.0.0 and a compiler embedding Mojave 1.0.0 for named libraries.
