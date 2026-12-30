# mysql

The MySQL and MariaDB driver for [Ziro](https://github.com/ziro-language/Ziro), written in Ziro over the database's own protocol.

```
zi add mysql
```

```zi
import Mysql.MySql;
import Std.Db.{Db, DbError};

class User {
    public int id = 0;
    public string name = "";
}

fn main(): Result<void, Error> {
    Db db = try MySql::open("mysql://app:secret@127.0.0.1:3306/shop", maxConnections: 10);
    int least = 10;
    List<User> users = try (try db.query("SELECT id, name FROM users WHERE score > ${least}")).into<User>();
    foreach (users as u) Console::printLine(u.name);
    return Ok();
}
```

Values in `${...}` travel apart from the SQL, as parameters of a prepared statement, so they cannot change what a query does. `Db`, transactions and rows come from `Std.Db`, which is the same for every database.

## The address

`mysql://user:password@host:port/database?ssl-mode=...&ssl-ca=...&timeout=...`

The port is 3306 when left out. Write special characters in a name or password as `%40` and so on.

| `ssl-mode` | Meaning |
|---|---|
| `PREFERRED` | TLS when the server offers it, without checking its certificate. The default. |
| `DISABLED` | No TLS. |
| `REQUIRED` | TLS or no connection. The certificate is not checked. |
| `VERIFY_CA` | The certificate must come from a trusted root: the system's, or those in the PEM file `ssl-ca` names. |
| `VERIFY_IDENTITY` | The same, and it must be for the host in the address. |

For a server reached over the internet, use `VERIFY_IDENTITY`: the first three do not notice someone in between.

`timeout` is how many seconds the server may stay silent during a query before it is an error: 600 when left out, `0` for no limit. The connection is closed then, but the server may go on with the query. Raise it for work that takes long, such as changing a large table.

## What it does

- Logins with `mysql_native_password` and `caching_sha2_password`.
- Text is utf8mb4. `DATETIME` and `TIMESTAMP` are read and written as UTC.
- `DECIMAL` becomes Ziro's `decimal`, exactly.
- A connection that the server closed because it was idle (`wait_timeout`) is replaced before a query uses it.
- Prepared statements are kept on each connection and used again.

## Permissions

It asks for `network`, to reach your server, and `files`, to read the `ssl-ca` file.

## Tests

```
zi test
MYSQL_URL=mysql://app:secret@127.0.0.1:3306/test zi test
```

Without `MYSQL_URL`, only the tests that need no server do anything. The others make and drop tables whose names start with `zi_test_`.
