# DBC integration

Use the `dbcparser` build dependency from [canforge-rs](https://github.com/redpesk-common/canforge-rs) to generate a Rust message pool. The repository examples demonstrate the complete Cargo setup.

The multiplexing example generates code in `build.rs`:

```rust
use dbcparser::gencode::{DbcParser, DEFAULT_HEADER};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let dbc_infile = "../samples/dbc_multiplexing/dbc/multiplexing.dbc";
    println!("cargo:rerun-if-changed={dbc_infile}");
    DbcParser::new("DbcModel3")
        .dbcfile(dbc_infile)
        .outfile("./src/__can-multiplexing.rs")
        .header(DEFAULT_HEADER)
        .range_check(true)
        .serde_json(true)
        .whitelist(vec![322])
        .generate()?;
    Ok(())
}
```

This is the generation portion of the example; retain the existing build script's conditional AFB configuration when adapting it. The whitelist restricts generation to CAN ID 322.

In the application binding, include the generated source, instantiate the message pool and register its API using `dbcapi::create_pool_verbs`. Declare the backend dependency with `require_api(config.sock_api)` and finalize the API after registering the verbs.

```rust
include!("./__can-multiplexing.rs");
use crate::DbcModel3::CanMsgPool;
// Inside binding_init, after creating can_api:
let pool = Box::new(CanMsgPool::new(config.api_uid));
create_pool_verbs(rootv4, can_api, jconf, pool)?;
```

Configure `uid`, `sock_api` and `sock_evt` for the DBC binding. These keys are read by `create_pool_verbs`; `sock_api` identifies the core API. The core binding separately uses `event_uid` for its notification name.

See `examples/bms`, `examples/model3` and `examples/dbc_multiplexing` for complete implementations.
