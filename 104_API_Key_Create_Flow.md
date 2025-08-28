
# API Key Creation Flow

This document explains the flow of creating a new API key for a merchant in Hyperswitch, from the API request to the database operations.

## 1. API Request

The process starts with a `POST` request to the `/api_keys/:merchant_id` endpoint. The request body should contain the details of the API key to be created, as shown in the example below:

```json
{
  "name": "API Key 1",
  "description": null,
  "expiration": "2038-01-19T03:14:08.000Z"
}
```

In the authentication header, the `merchant_id` of the merchant for whom the API key is being created should be provided.

## 2. Route Handling: `router/src/routes/api_keys.rs`

The `POST /api_keys/:merchant_id` request is handled by the `api_key_create` function in `crates/router/src/routes/api_keys.rs`. This function is responsible for:

- Deserializing the request body into a `api_types::CreateApiKeyRequest` struct.
- Extracting the `merchant_id` from the URL path.
- Calling the `api::server_wrap` function to handle authentication, logging, and other common tasks.
- Passing the core logic for creating an API key as a closure to `api::server_wrap`.

```rust
// crates/router/src/routes/api_keys.rs

#[instrument(skip_all, fields(flow = ?Flow::ApiKeyCreate))]
pub async fn api_key_create(
    state: web::Data<AppState>,
    req: HttpRequest,
    path: web::Path<common_utils::id_type::MerchantId>,
    json_payload: web::Json<api_types::CreateApiKeyRequest>,
) -> impl Responder {
    let flow = Flow::ApiKeyCreate;
    let payload = json_payload.into_inner();
    let merchant_id = path.into_inner();

    Box::pin(api::server_wrap(
        flow,
        state,
        &req,
        payload,
        |state, auth_data, payload, _| async {
            api_keys::create_api_key(state, payload, auth_data.key_store).await
        },
        // ...
    ))
    .await
}
```

## 3. Core Logic: `router/src/core/api_keys.rs`

The `create_api_key` function in `crates/router/src/core/api_keys.rs` contains the core business logic for creating a new API key. It performs the following steps:

1.  **Generate Plaintext API Key:** It generates a new plaintext API key using `PlaintextApiKey::new()`.

    ```rust
    let plaintext_api_key = PlaintextApiKey::new(consts::API_KEY_LENGTH);
    ```

2.  **Hash API Key:** It hashes the plaintext API key using the BLAKE3 algorithm with a keyed hash.

    ```rust
    let hash_key = api_key_config.get_hash_key()?;
    let hashed_api_key = plaintext_api_key.keyed_hash(hash_key.peek()).into();
    ```

3.  **Create `ApiKeyNew` struct:** It creates a new `storage::ApiKeyNew` struct with the details of the API key.

    ```rust
    let api_key = storage::ApiKeyNew {
        key_id: PlaintextApiKey::new_key_id(),
        merchant_id: merchant_id.to_owned(),
        name: api_key.name,
        description: api_key.description,
        hashed_api_key,
        prefix: plaintext_api_key.prefix(),
        created_at: date_time::now(),
        expires_at: api_key.expiration.into(),
        last_used: None,
    };
    ```

4.  **Insert into Database:** It inserts the new `ApiKey` into the database using `store.insert_api_key()`.

    ```rust
    let api_key = store
        .insert_api_key(api_key)
        .await
        .change_context(errors::ApiErrorResponse::InternalServerError)
        .attach_printable("Failed to insert new API key")?;
    ```

5.  **Add to Decision Service:** It adds the API key to the authentication decision service, which is used to cache API keys for faster validation.

    ```rust
    authentication::decision::spawn_tracked_job(
        async move {
            authentication::decision::add_api_key(
                // ...
            )
            .await
        },
        authentication::decision::ADD,
    );
    ```

6.  **Schedule Expiry Task:** If the API key has an expiration date, it schedules a task to send an email reminder to the merchant before the key expires.

    ```rust
    #[cfg(feature = "email")]
    {
        if api_key.expires_at.is_some() {
            // ...
            add_api_key_expiry_task(store, &api_key, expiry_reminder_days)
                .await
                // ...
        }
    }
    ```

7.  **Return Response:** It returns a `CreateApiKeyResponse` containing the plaintext API key and other details.

    ```rust
    Ok(ApplicationResponse::Json(
        (api_key, plaintext_api_key).foreign_into(),
    ))
    ```

This flow ensures that a new API key is created securely and with all the necessary configurations in place.
