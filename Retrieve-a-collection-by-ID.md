Example:

```rs
use flow_rust_sdk::*;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut connection = FlowConnection::new("grpc://localhost:3569").await?;

    let result = connection.get_collection(hex::decode("HEX_ENCODED_COLLECTION_ID")?).await?;

    println!("Got Collection: {:?}", result);
    Ok(())
}
```
