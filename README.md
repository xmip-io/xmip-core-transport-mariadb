# xmip-core-transport-mariadb

MariaDB transport: a table in a MariaDB database, where a producer inserts
and an integrator polls. One row of a query is one Stream: the query's last
column is what Xmip carries, its first names the row. A Receive Location runs
its query and hands each row up; a Send Location inserts the Stream as one
column of one row. A MySQL server is
[xmip-core-transport-mysql](https://github.com/xmip-io/xmip-core-transport-mysql)'s,
over the same protocol. A technology of
[xmip-core-transport](https://github.com/xmip-io/xmip-core-transport).

The transport is every SQL (Structured Query Language) technology's,
`transport::sql::SqlTransport`, over the MySQL family's wire,
`transport::sql::family::Plugged`, of which this crate's `MariaDb` is a
member. What is MariaDB's own is `MariaDb`'s: its name and scheme, its
settings, and the plugin its own secret goes out in first. The MariaDB
dialect in the mode the session reads, the login, and the far end its
loopback serves (`transport::sql::family::accept_one` and `taken`) are the
family's, written once for MariaDB and MySQL. The query, the `accept`
statement, the payload column (ADR-0038), where a send target puts its row
and the connections kept per server and database are the capability's, said
once in [xmip-core-transport](https://github.com/xmip-io/xmip-core-transport)'s
README.

The protocol is
[xmip-core-library-mariadb](https://github.com/xmip-io/xmip-core-library-mariadb)'s,
both halves: the client/server protocol on port 3306, `COM_QUERY` with rows
as text, the client this crate queries and inserts with, and the far end its
tests and the System Tests serve.

The origin URI (Uniform Resource Identifier) is
`mariadb://server/<database>?row=<name>`. A send target is
`mariadb://host:3306/<database>/<table>/<column>`,
`host:3306/<database>/<table>/<column>` or `<table>/<column>` on the
configured server and database.

## Acknowledgement

A row is consumed by the `accept` statement after its cycle, as for every SQL
technology (`transport::sql::accept`). On MariaDB:

- **The parameter** is `?`, a MariaDB prepared statement's placeholder:
  `DELETE FROM inbox WHERE id = ?`, or an `UPDATE` of a status column. The
  client sends the statement as text (`COM_QUERY`), the row's name in place
  of `?`.
- **The literal** is MariaDB's string literal, as `xmip-core-library-sql`
  writes it in the mode the session reads (`mariadb::Client::dialect`):
  `sql::MARIADB`, a backslash escaped, or `sql::MARIADB_NO_BACKSLASH_ESCAPES`
  where the status flags of the server's greeting or its last OK carry
  `NO_BACKSLASH_ESCAPES` (`0x0200`). A quote is written `''` in both. The
  same dialect writes the INSERT: backtick identifiers, the table and column
  always quoted, the `X'…'` literal for a binary column.
- **The commit** is the server's: the connection kept for the server and
  database commits each statement itself (autocommit).

A query that consumes as it reads is a `DELETE … RETURNING`. Over the text
protocol a BLOB (binary large object) comes back as raw bytes, so a binary column's receive query
spells it out: `SELECT id, CONCAT('0x', HEX(payload)) FROM inbox`.

## Security

- **The wire.** Clear, or Xmip's TLS (Transport Layer Security,
  `xmip-core-library-tls`, ADR-0033)
  where `tls = true`, on receive and on send alike, since a Receive Location
  polls as a client. TLS starts after the greeting and before the login, the
  server's certificate checked against the operating system's trust store for
  the address's host or `tls_name`. A server that offers no TLS is then
  refused, never spoken to in the clear.
- **What it presents.** A password in a login plugin, and a client
  certificate (`Configured::FRAMES`). The password is the Location's own
  `secret` for its `user`, in the plugin the server names, MariaDB's
  `mysql_native_password` first (`Configured::OWN`), or a Party's identity
  for the user its value names (ADR-0019 clause 3). Each plugin's answers are
  its own module's,
  [xmip-core-authenticate-mysql-native-password](https://github.com/xmip-io/xmip-core-authenticate-mysql-native-password)
  and
  [xmip-core-authenticate-caching-sha2-password](https://github.com/xmip-io/xmip-core-authenticate-caching-sha2-password),
  which the root's `transport-mariadb` links and hands in through
  `transport::sql::plugins`; this crate computes none (ADR-0068). A
  certificate, a Party's or Xmip's own, is read as each login starts and
  presented in the TLS where the server asks for one, by the `mutual-tls`
  module's presenter, which the root's `transport-mariadb` links too
  (ADR-0019, amendment 2026-12-05); in the clear it is passed over. A Location presenting nothing logs in with no secret, and a
  password presented in no plugin is refused in words.
- **The far end** checks a login by the `Admit` it is handed
  (`Plugged::admitting`), and refuses every login where it is handed none.
- **Not spoken yet.** MariaDB's other login plugins, `ed25519` and `gssapi`
  among them: an account that uses one refuses the login (open problem 278).

## The declaration

`src/declaration.rs` declares the settings and the scheme `mariadb`, which `MariaDb` hands the family's wire and the wire `transport::sql`'s `Configured`; the crate builds with its `declaration` feature alone, as the capability's guide says: [The declaration](https://github.com/xmip-io/xmip-core-transport/blob/main/doc/adding-a-transport.md#the-declaration). All but `tls` and `tls_name` are what every SQL Location declares (`transport::sql`); `tls_name` is the capability's, and `transport::sql::client_tls` reads both.

| setting | side | default | what it sets |
| --- | --- | --- | --- |
| `database` | both | required | the database logged in to; a target's where it names none |
| `user` | both | required | the user logged in as |
| `query` | receive | `SELECT id, payload FROM inbox ORDER BY id` | what a receive runs: first column the name, last the Stream |
| `accept` | receive | optional | the statement that consumes an accepted row |
| `column` | both | `binary` | whether the payload column holds bytes or text |
| `encoding` | both | `utf-8` | a text column's Unicode form |
| `timeout` | both | optional | the wait on a server stopping mid-answer; unbounded when unset |
| `tls` | both | `false` | TLS before the login |
| `tls_name` | both | optional | the name the server's certificate is checked for |

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
