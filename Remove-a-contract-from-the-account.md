Example:

```rs
use flow_rust_sdk::*;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut connection = FlowConnection::new("grpc://localhost:3569").await?;

    let payer = "f8d6e0586b0a20c7";
    let payer_private_key = "324db577a741a9b7a2eb6cef4e37e72ff01a554bdbe4bd77ef9afe1cb00d3cec";
    let payer_private_key_id = 0;

    let send_transaction_response = connection.remove_contract("HelloWorld", payer, payer_private_key, payer_private_key_id).await?;

    println!("Transaction sent: {:?}", &send_transaction_response);

    let transaction_result = connection.get_transaction_result(send_transaction_response.id).await?;

    println!("Transaction status: {:?}", &transaction_result.status);
    println!("Transaction code: {:?}", &transaction_result.status_code);
    Ok(())
}
```
