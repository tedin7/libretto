This is a Blood package (`package.blood` + `libretto.blood` + `libretto_tests.blood`).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood map --sig` for exported APIs.
Run `blood check --all-errors`, `blood test`, and `blood lint` after edits.
Keep `caps: []`, zero `unsafe`, and zero FFI; `libretto` depends only on Blood's official `zip` package.
