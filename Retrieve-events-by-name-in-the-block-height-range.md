Example:

```rs
use flow_rust_sdk::*;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut connection = FlowConnection::new("grpc://localhost:3569").await?;

    let result = connection.get_events_for_height_range("my_custom_event", 0, 10000).await?; // this is a lot of blocks to search, just keep that in mind.

    println!("Got Events: {:?}", result);
    Ok(())
}
```