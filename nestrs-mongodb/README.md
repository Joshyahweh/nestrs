# nestrs-mongodb

Mongoose-style MongoDB adapter for the [nestrs](https://crates.io/crates/nestrs) framework — the Rust equivalent of [`@nestjs/mongoose`](https://docs.nestjs.com/techniques/mongodb).

```rust,ignore
use nestrs_mongodb::{MongoModule, MongoService, MongoOptions, Document, MongoRepository};
use bson::oid::ObjectId;
use serde::{Serialize, Deserialize};

#[derive(Debug, Clone, Serialize, Deserialize, Document)]
#[schema(collection = "users", timestamps)]
struct User {
    #[serde(skip_serializing_if = "Option::is_none")]
    _id: Option<ObjectId>,
    #[prop(index = "unique")]
    email: String,
    name: String,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    created_at: Option<bson::DateTime>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    updated_at: Option<bson::DateTime>,
}

#[tokio::main]
async fn main() {
    MongoModule::for_root("mongodb://127.0.0.1:27017");
    MongoModule::for_feature("app");
    let svc = MongoService::new();
    let users: MongoRepository<User> = MongoRepository::for_feature(&svc).await.unwrap();
    let mut doc = User {
        _id: None,
        email: "ada@example.com".into(),
        name: "Ada".into(),
        created_at: None,
        updated_at: None,
    };
    users.insert_one(&mut doc).await.unwrap();
}
```

## What you get

- `MongoModule::for_root(uri)` / `for_root_with_options` / `for_root_async` — global singleton client + named-database service.

```rust,ignore
MongoModule::for_root_async(|| async {
    Ok(MongoOptions::new(std::env::var("MONGO_URI")?))
})
.await?;
let users = svc.model::<User>().await?;
```
- `MongoService` — async client / database / ping / list-databases helpers, plus `model::<T>()` (`@InjectModel` analogue), ready to inject.
- `Document` derive macro + `#[schema(...)]` / `#[prop(...)]` attributes for typed Mongoose-style schemas (collection name, indexes, defaults, renames, refs).
- `MongoRepository<T>` — typed CRUD wrapper over a `Collection<T>`: `find_by_id`, `find_one`, `find`, `insert_one`, `insert_many`, `update_one`, `update_many`, `replace_one`, `delete_one`, `delete_many`, `count_documents`, `find_one_and_*`.
- `MongoOptions` builder for non-default URIs (app name, timeouts, direct-connection, replica-set).

## Feature flags

- `default = []` — TLS via `rustls`, BSON 3 (`mongodb` feature `bson-3`, codec `compat-3-3-0`).
- `dns-resolver` — `mongodb+srv://` Atlas-style seed lists (pulls `hickory-*`).
- `all` — convenience for everything.

## Upgrading from 1.7.1

2.0.0 publishes `bson` 3 and `mongodb` 3.10 with the `bson-3` feature, and re-exports both crates. Apps that depend on `mongodb` directly need the same feature:

```toml
mongodb = { version = "3.10", features = ["bson-3"] }
bson = "3"
```

`Filter` and `Update` wrap `bson` 3 documents.

## License

MIT OR Apache-2.0.