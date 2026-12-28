# blood-mysql

Pure-Blood MySQL/MariaDB client (`namespace mysql`).

- Read `README.md` for public API and limitations.
- `blood check` and `blood lint` must stay clean.
- `blood test` runs unit tests offline; integration tests self-skip unless `MYSQL_TEST_*` env vars are set.
- `package.blood` pins dependencies on Blood's official `tls` and `tls.io` via `.Blood`; `package.lock` must be updated with `blood pkg lock` when the compiler version changes.
- Zero C FFI and zero `unsafe` in `.blood` files.
