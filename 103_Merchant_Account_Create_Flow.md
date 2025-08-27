
# Merchant Account Creation Flow

This document explains the flow of creating a new merchant account in Hyperswitch, from the API request to the database operations.

## 1. API Request

The process starts with a `POST` request to the `/accounts` endpoint. The request body should contain the details of the merchant account to be created, as shown in the example below:

```json
{
  "merchant_id": "merchant_12345",
  "merchant_name": "NewAge Retailer",
  "merchant_details": {
    "primary_contact_person": "John Test",
    "primary_email": "JohnTest@test.com",
    "primary_phone": "sunt laborum",
    "secondary_contact_person": "John Test2",
    "secondary_email": "JohnTest2@test.com",
    "secondary_phone": "cillum do dolor id",
    "website": "https://www.example.com",
    "about_business": "Online Retail with a wide selection of organic products for North America",
    "address": {
      "line1": "1467",
      "line2": "Harrison Street",
      "line3": "Harrison Street",
      "city": "San Fransico",
      "state": "California",
      "zip": "94122",
      "country": "US",
      "first_name":"john",
      "last_name":"Doe"
    }
  },
  "return_url": "https://google.com/success",
  "webhook_details": {
    "webhook_version": "1.0.1",
    "webhook_username": "ekart_retail",
    "webhook_password": "password_ekart@123",
    "webhook_url":"https://webhook.site",
    "payment_created_enabled": true,
    "payment_succeeded_enabled": true,
    "payment_failed_enabled": true
  },
  "sub_merchants_enabled": false,
  "parent_merchant_id":"merchant_123",
  "metadata": {
    "city": "NY",
    "unit": "245"
  },
  "primary_business_details": [
    {
      "country": "US",
      "business": "default"
    }
  ]
}
```

## 2. Route Handling: `router/src/routes/admin.rs`

The `POST /accounts` request is handled by the `merchant_account_create` function in `crates/router/src/routes/admin.rs`. This function is responsible for:

- Deserializing the request body into a `admin::MerchantAccountCreate` struct.
- Calling the `api::server_wrap` function to handle authentication, logging, and other common tasks.
- Passing the core logic for creating a merchant account as a closure to `api::server_wrap`.

```rust
// crates/router/src/routes/admin.rs

#[instrument(skip_all, fields(flow = ?Flow::MerchantsAccountCreate))]
pub async fn merchant_account_create(
    state: web::Data<AppState>,
    req: HttpRequest,
    json_payload: web::Json<admin::MerchantAccountCreate>,
) -> HttpResponse {
    let flow = Flow::MerchantsAccountCreate;
    let payload = json_payload.into_inner();
    // ...
    Box::pin(api::server_wrap(
        flow,
        state,
        &req,
        payload,
        |state, auth, req, _| create_merchant_account(state, req, auth),
        &auth::AdminApiAuth,
        api_locking::LockAction::NotApplicable,
    ))
    .await
}
```

## 3. Core Logic: `router/src/core/admin.rs`

The `create_merchant_account` function in `crates/router/src/core/admin.rs` contains the core business logic for creating a new merchant account. It performs the following steps:

1.  **Generate Keys:** It generates a new AES-256 key for the merchant and a publishable key.

    ```rust
    let key = services::generate_aes256_key()
        .change_context(errors::ApiErrorResponse::InternalServerError)
        .attach_printable("Unable to generate aes 256 key")?;
    let publishable_key = create_merchant_publishable_key();
    ```

2.  **Create Key Store:** It creates a `MerchantKeyStore` for the new merchant, which will be used to store the merchant's API key and other sensitive information.

    ```rust
    let key_store = domain::MerchantKeyStore {
        merchant_id: merchant_id.clone(),
        key: domain_types::crypto_operation(
            // ...
        )
        .await?,
        created_at: date_time::now(),
    };
    ```

3.  **Create Domain Model:** It creates a `domain::MerchantAccount` from the incoming request. This involves validating the request data, encrypting sensitive information, and setting default values.

    ```rust
    let domain_merchant_account = req
        .create_domain_model_from_request(&state, key_store.clone(), &merchant_id)
        .await?;
    ```

4.  **Insert into Database:** It inserts the new `MerchantAccount` and `MerchantKeyStore` into the database.

    ```rust
    db.insert_merchant_key_store(key_manager_state, key_store.clone(), &master_key.to_vec().into())
        .await
        .to_duplicate_response(errors::ApiErrorResponse::DuplicateMerchantAccount)?;

    let merchant_account = db
        .insert_merchant(key_manager_state, domain_merchant_account, &key_store)
        .await
        .to_duplicate_response(errors::ApiErrorResponse::DuplicateMerchantAccount)?;
    ```

5.  **Create Default Business Profile:** It creates a default business profile for the new merchant.

    ```rust
    CreateProfile::new(self.primary_business_details.clone())
        .create_profiles(state, &mut domain_merchant_account, &key_store)
        .await?;
    ```

6.  **Insert Merchant Configs:** It inserts default configurations for the merchant into the `configs` table.

    ```rust
    insert_merchant_configs(db, &merchant_id).await?;
    ```

7.  **Return Response:** It returns a `MerchantAccountResponse` containing the details of the newly created merchant account.

    ```rust
    Ok(service_api::ApplicationResponse::Json(
        api::MerchantAccountResponse::foreign_try_from(merchant_account)
            .change_context(errors::ApiErrorResponse::InternalServerError)
            .attach_printable("Failed while generating response")?,
    ))
    ```

This flow ensures that a new merchant account is created securely and with all the necessary configurations in place.
