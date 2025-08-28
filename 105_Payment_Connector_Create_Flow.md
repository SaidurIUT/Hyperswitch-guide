
# Payment Connector Creation Flow

This document explains the flow of creating a new payment connector for a merchant account in Hyperswitch, from the API request to the database operations.

## 1. API Request

The process starts with a `POST` request to the `/account/:account_id/connectors` endpoint. The request body should contain the details of the payment connector to be created, as shown in the example below:

```json
{
    "connector_type": "payment_processor",
    "connector_name": "stripe",
    "connector_account_details": {
        "auth_type": "HeaderKey",
        "api_key": "your_stripe_api_key"
    },
    "test_mode": true,
    "disabled": false,
    "payment_methods_enabled": [
        {
            "payment_method": "card",
            "payment_method_types": [
                {
                    "payment_method_type": "credit",
                    "card_networks": [
                        "Visa",
                        "Mastercard"
                    ]
                }
            ]
        }
    ],
    "metadata": {
        "city": "NY",
        "unit": "245"
    },
    "connector_webhook_details": {
        "merchant_secret": "MyWebhookSecret"
    },
    "business_country": "US",
    "business_label": "default"
}
```

## 2. Route Handling: `router/src/routes/admin.rs`

The `POST /account/:account_id/connectors` request is handled by the `connector_create` function in `crates/router/src/routes/admin.rs`. This function is responsible for:

- Deserializing the request body into a `admin::MerchantConnectorCreate` struct.
- Extracting the `merchant_id` from the URL path.
- Calling the `api::server_wrap` function to handle authentication, logging, and other common tasks.
- Passing the core logic for creating a payment connector as a closure to `api::server_wrap`.

```rust
// crates/router/src/routes/admin.rs

#[instrument(skip_all, fields(flow = ?Flow::MerchantConnectorsCreate))]
pub async fn connector_create(
    state: web::Data<AppState>,
    req: HttpRequest,
    path: web::Path<common_utils::id_type::MerchantId>,
    json_payload: web::Json<admin::MerchantConnectorCreate>,
) -> HttpResponse {
    let flow = Flow::MerchantConnectorsCreate;
    let payload = json_payload.into_inner();
    let merchant_id = path.into_inner();
    Box::pin(api::server_wrap(
        flow,
        state,
        &req,
        payload,
        |state, auth_data, req, _| {
            let merchant_context = domain::MerchantContext::NormalMerchant(Box::new(
                domain::Context(auth_data.merchant_account, auth_data.key_store),
            ));
            create_connector(state, req, merchant_context, auth_data.profile_id)
        },
        // ...
    ))
    .await
}
```

## 3. Core Logic: `router/src/core/admin.rs`

The `create_connector` function in `crates/router/src/core/admin.rs` contains the core business logic for creating a new payment connector. It performs the following steps:

1.  **Get Merchant Account:** It first retrieves the merchant account from the database.

2.  **Validate Connector:** It validates the connector name and type.

3.  **Create `MerchantConnectorAccount`:** It creates a new `storage::MerchantConnectorAccountNew` struct with the details from the request. This includes encrypting the `connector_account_details` before storing them.

    ```rust
    let new_merchant_connector_account =
        // ...
        FromRequestEncryptableMerchantConnectorAccount::try_from((&req, &profile_id))?
            .to_storage_model(key_manager_state, key_store.key.peek())
            .await?;
    ```

4.  **Insert into Database:** It inserts the new `MerchantConnectorAccount` into the database.

    ```rust
    db.insert_merchant_connector_account(key_manager_state, new_merchant_connector_account, key_store)
        .await
        // ...
    ```

5.  **Return Response:** It returns a `MerchantConnectorResponse` containing the details of the newly created connector.

    ```rust
    Ok(service_api::ApplicationResponse::Json(
        api::MerchantConnectorResponse::foreign_try_from(mca).change_context(
            errors::ApiErrorResponse::InternalServerError,
        )?,
    ))
    ```

This flow ensures that a new payment connector is created securely and associated with the correct merchant account.
