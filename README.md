# blood-mysql

Pure-Blood MySQL/MariaDB client for [Blood](https://blood-lang.org).

No C bindings, no `libmysqlclient`, no `unsafe`. It implements the MySQL wire protocol directly in Blood using `std` and Blood's `pkg/tls` / `pkg/tls.io` for optional TLS 1.3.

> [!WARNING]
> **Blood and this package are early pre-alpha.** Blood's cryptography and TLS are unaudited. Do not use this package in production.

## Features

- MySQL protocol v10 over TCP (IPv4/IPv6), optional TLS 1.3
- Authentication plugins:
  - `mysql_native_password` (SHA-1 scramble)
  - `caching_sha2_password` (SHA-256 scramble, fast auth, full auth over TLS, and full auth over plaintext using RSA-OAEP)
  - `sha256_password` (over TLS or with RSA-OAEP public-key exchange)
  - `mysql_clear_password` (TLS only)
  - auth-switch and `AuthMoreData` flows
- Text-protocol queries (`COM_QUERY`) with:
  - typed values (`Int`, `Uint`, `Float`, `Decimal`, `Text`, `Bytes`, `Null`)
  - column metadata and multi-row result sets
  - multiple result sets (stored procedures)
  - affected rows, last insert id, warnings, server status
  - packets larger than 16 MiB (multi-packet framing in both directions)
- Client-side `?` parameter binding with safe hex literals (text, bytes, numbers, booleans, null)
- Transactions (`begin`, `commit`, `rollback`)
- `COM_PING`, `COM_INIT_DB`, `COM_QUIT`
- Connect/read/write timeouts and bounded packet size
- Low-level packet, result, auth, and RSA-OAEP unit tests

## Install

Blood has no central package registry; packages are installed from Git. The package name is `mysql` (the repository is `blood-mysql`), so pass `--name mysql`:

```sh
blood pkg add github:festoinc/blood-mysql@v0.1.0 --name mysql
```

Follow the printed lines: add the `Grant` lines to your `package.blood` (or `workspace.blood`), re-run with the printed `--caps` flags, then lock:

```sh
blood pkg lock
```

The resulting manifest looks like this:

```blood
Package {
    name: "app"
    version: "0.1.0"
    entry: "app.main"
    deps: [
        Dep {
            name: "mysql"
            source: .Git { url: "https://github.com/festoinc/blood-mysql.git", tag: "v0.1.0" }
            caps: [.Clock, .Fs, .Net, .Random]
        }
    ]
    grants: [
        Grant { via: ["mysql", "tls"], caps: [.Fs] }
        Grant { via: ["mysql", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```

A program can provide the host layers with `provide { std.sys.Host } { ... }`.

## Quick start

```blood
namespace app

pub fn main() fails { mysql.Error, std.sys.IoError } {
    provide { std.sys.Host } {
        let cfg = mysql.Config {
            host: "127.0.0.1",
            port: 3306u16,
            username: "reader",
            password: "secret",
            database: "shop",
        }
        let client = mysql.Client.connect(cfg)?
        defer client.close()

        client.ping()?
        let inserted = client.exec_params(
            "INSERT INTO orders (customer, total) VALUES (?, ?)",
            [.Text("Ada"), .Int(4200i64)],
        )?
        let id = client.last_insert_id()

        let result = client.query_params(
            "SELECT id, customer, total FROM orders WHERE id = ?",
            [.Uint(id)],
        )?
        let row = result.sets[0].rows[0]
        std.sys.Stdio.write_out("inserted ${inserted} row(s), id=${row.values[0].as_u64() ?? 0u64}\n")?
    }
}
```

Or connect from a URL:

```blood
let client = mysql.Client.connect_url(
    "mysql://reader:secret@127.0.0.1:3306/shop?tls=verify-full",
)?
```

## API overview

### Configuration

`mysql.Config` fields:

| Field | Default | Meaning |
|---|---|---|
| `host` | `"127.0.0.1"` | Server hostname or IP |
| `port` | `3306` | Server port |
| `username` | `"root"` | MySQL user |
| `password` | `""` | Password (`std.Show` redacts it) |
| `database` | `""` | Default database |
| `tls` | `.Disable` | `.Disable`, `.Require`, `.VerifyFull` |
| `connect_timeout_ms` | `10_000` | Dial + handshake deadline (`0` = none) |
| `read_timeout_ms` | `0` | Per-response read deadline (`0` = none) |
| `write_timeout_ms` | `0` | Per-request write deadline (`0` = none) |
| `max_packet_bytes` | `67_108_864` | Maximum accepted packet (64 MiB) |
| `charset` | `45` | Handshake charset (`utf8mb4_general_ci`) |

`mysql.Config.from_url("mysql://user:pass@host:port/db?params")` supports `mysql://` and `mariadb://`, percent-decoded credentials, bracketed IPv6 hosts, and query parameters:

- `tls=disable|require|verify-full` (also accepts `ssl-mode=...`)
- `connect_timeout_ms`, `read_timeout_ms`, `write_timeout_ms`
- `max_packet_bytes`
- `charset`

TLS notes:

- Blood's TLS stack is TLS 1.3 only.
- `Require` and `VerifyFull` verify the certificate chain and server identity against a trust store.
- `VerifyFull` requires a DNS hostname (IP literals are rejected).
- Use `Client.connect_with_roots(config, roots)` to supply a custom `tls.TrustStore` (for example from `tls.TrustStore.from_pem(pem)`).

### Connecting

| Function | Purpose |
|---|---|
| `Client.connect(config)` | Dial, handshake, authenticate, `SET NAMES utf8mb4` |
| `Client.connect_url(url)` | Parse URL then connect |
| `Client.connect_with_roots(config, roots)` | Connect with an explicit TLS trust store |
| `Client.connect_with_fd(config, fd)` | Use an already-connected plaintext socket (`std.os.Fd`) |
| `Client.close()` | Best-effort `COM_QUIT` and close the socket |

### Running statements

```blood
let result = client.query("SELECT id, name FROM users")?
let moved  = client.exec("UPDATE users SET name = 'Ada' WHERE id = 1")?
let result2 = client.query_params("SELECT * FROM users WHERE id = ?", [.Uint(1)])?
let moved2  = client.exec_params("DELETE FROM users WHERE id = ?", [.Uint(1)])?
```

- `query` / `query_params` return `QueryResult`.
- `exec` / `exec_params` return the affected row count (`u64`).
- `query_params` / `exec_params` use **client-side literal binding**, not MySQL server-side prepared statements. `?` placeholders are replaced with:
  - numbers as decimal literals
  - booleans as `1` / `0`
  - `Null` as `NULL`
  - text as `_utf8mb4 0x<hex>` (or `_utf8mb4 ''`)
  - bytes as `0x<hex>` (or `_binary ''`)
- Question marks inside strings, quoted identifiers, and comments are left alone, and binding respects the session's `NO_BACKSLASH_ESCAPES` flag.
- Other helper methods: `ping()`, `select_db(name)`, `begin()`, `commit()`, `rollback()`.
- Connection getters: `server_version()`, `connection_id()`, `using_tls()`, `auth_plugin()`, `server_status()`, `warnings()`, `affected_rows()`, `last_insert_id()`, `is_closed()`.

### Results

`QueryResult`:

```blood
pub struct QueryResult {
    pub sets: Vec<ResultSet>,
    pub affected_rows: u64,
    pub last_insert_id: u64,
    pub warnings: u16,
    pub status: u16,
}
```

`ResultSet` has `columns: Vec<Column>` and `rows: Vec<Row>`. `Row.values` is `Vec<Value>`.

`Value` variants and helpers:

```blood
pub enum Value { Null, Int(i64), Uint(u64), Float(f64), Decimal(str), Text(str), Bytes(Vec<u8>) }

v.is_null()
v.as_i64() -> Option<i64>
v.as_u64() -> Option<u64>
v.as_f64() -> Option<f64>
v.as_bool() -> Option<bool>
v.as_str() -> Option<str>
v.as_bytes() -> Option<Vec<u8>>
```

`Column` exposes `name`, `org_name`, `table`, `org_table`, `schema`, `charset`, `column_length`, `column_type`, `flags`, `decimals`, plus `type_name()`, `is_unsigned()`, `is_binary()`, `is_not_null()`, `is_primary_key()`.

`ResultSet` helpers: `column_index(name)`, `cell(row, column)`.

### Errors

```blood
pub enum Error {
    Config(str),
    Io(str),
    Timeout(str),
    Protocol(ProtocolError),
    Server(ServerError),
    Auth(str),
    Tls(str),
    Closed,
    BufferLimit(str),
    Unsupported(str),
}
```

`ServerError` carries `code`, `sqlstate`, and `message`, with predicates such as `is_access_denied()`, `is_unknown_database()`, `is_no_such_table()`, `is_bad_field()`, `is_duplicate_entry()`, `is_deadlock()`, `is_lock_wait_timeout()`, and `is_retryable()`.

Server errors leave the connection synchronized and usable. I/O, timeout, TLS, and protocol failures mark the client closed.

## Authentication matrix

| Plugin | Plaintext | TLS 1.3 |
|---|---|---|
| `mysql_native_password` | Yes | Yes |
| `caching_sha2_password` | Fast auth, or full auth via RSA-OAEP | Fast or full auth |
| `sha256_password` | RSA-OAEP public-key exchange | Plain password |
| `mysql_clear_password` | Refused | Yes |

RSA-OAEP uses SHA-1/MGF1-SHA1 as MySQL requires. The server's public key is parsed from PEM (SubjectPublicKeyInfo DER) and validated with `tls.rsa_key_ok` before use.

## Tested against

- MariaDB 11.8 (TLS 1.3, `mysql_native_password`, stored-procedure multi-results)
- MySQL 8.4 (TLS 1.3, `caching_sha2_password` fast/full auth, `sha256_password`, RSA-OAEP over plaintext, >16 MiB packets)

## Local test lab

Unit tests need no database and no network:

```sh
blood test
```

Integration tests self-skip unless `MYSQL_TEST_PORT` is set.

```sh
docker compose up -d
MYSQL_TEST_PORT=13306 MYSQL_TEST_USER=reader MYSQL_TEST_PASSWORD=labpass MYSQL_TEST_DATABASE=shop \
MYSQL_TEST_PROC_PORT=13306 MYSQL_TEST_PROC_USER=reader MYSQL_TEST_PROC_PASSWORD=labpass MYSQL_TEST_PROC_DATABASE=shop \
  blood test -k integration
```

Test MySQL 8 (`caching_sha2_password` + RSA):

```sh
MYSQL_TEST_PORT=13307 MYSQL_TEST_USER=reader MYSQL_TEST_PASSWORD=labpass MYSQL_TEST_DATABASE=shop \
  blood test -k integration
```

TLS test with a custom CA:

```sh
MYSQL_TEST_TLS_PORT=13307 MYSQL_TEST_TLS_HOST=localhost \
MYSQL_TEST_TLS_USER=reader MYSQL_TEST_TLS_PASSWORD=labpass MYSQL_TEST_TLS_DATABASE=shop \
MYSQL_TEST_CA=/path/to/ca.pem \
  blood test -k "TLS 1.3"
```

## Limitations

- **TLS 1.3 only**, because Blood's TLS implementation is TLS 1.3 only. TLS 1.2 servers cannot use `.Require`/`.VerifyFull` (plaintext with native auth or RSA-OAEP full auth still works).
- **No server-side prepared statements** (`COM_STMT_PREPARE` / binary protocol). Parameter methods use client-side literal binding and are safe with respect to SQL syntax, but are not binary protocol execution.
- **No TLS client certificates / mTLS**; the current `tls.ClientConfig` exposes server name and trust roots only.
- **No compression** (`CLIENT_COMPRESS` / `CLIENT_ZSTD_COMPRESSION_ALGORITHM`).
- **No multi-statements** (`CLIENT_MULTI_STATEMENTS` is not negotiated). Stored procedures returning multiple result sets are supported.
- **No `LOAD DATA LOCAL INFILE`**; the client refuses local-infile requests.
- **No connection pooling, automatic reconnect, or query cancellation.**
- **No auth plugins beyond the four listed above** (for example `ed25519`, `unix_socket`, GSSAPI/SSPI are not implemented).
- Single-threaded, synchronous linear `Client`; use one client per task if you need concurrency.
- Blood's crypto/TLS are unaudited pre-alpha code. Not for production.

## Credits

- [Blood](https://github.com/anomalyco/blood) (`pkg/tls`, `pkg/tls.io`, `pkg/redis` patterns), MIT.
- MySQL client/server protocol documentation.
- Implementation and tests written in pure Blood.

## License

MIT — see [LICENSE](LICENSE).
