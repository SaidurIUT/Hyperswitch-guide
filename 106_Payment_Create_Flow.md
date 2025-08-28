
# Payment Creation Flow

This document explains the end-to-end flow of creating a payment in Hyperswitch, from the API request to the interaction with the payment connector.

## 1. API Request

The process starts with a `POST` request to the `/payments` endpoint. The request body contains all the necessary details for creating a payment, including the amount, currency, payment method data, and customer information.

```json
{
    "amount": 6540,
    "currency": "USD",
    "confirm": true,
    "capture_method": "automatic",
    "payment_method_data": {
        "card": {
            "card_number": "4242424242424242",
            "card_exp_month": "10",
            "card_exp_year": "25",
            "card_cvc": "123"
        }
    }
    // ... other fields
}
```

## 2. Route Handling: `router/src/routes/app.rs` and `router/src/routes/payments.rs`

The `POST /payments` request is routed to the `payments_create` function in `crates/router/src/routes/payments.rs`. This is defined in `crates/router/src/routes/app.rs`:

```rust
// crates/router/src/routes/app.rs

#[cfg(feature = "v1")]
impl Payments {
    pub fn server(state: AppState) -> Scope {
        let mut route = web::scope("/payments").app_data(web::Data::new(state));

        // ...

        #[cfg(feature = "oltp")]
        {
            route = route
                .service(web::resource("").route(web::post().to(payments::payments_create)))
                // ...
        }
        route
    }
}
```

The `payments_create` function in `crates/router/src/routes/payments.rs` is the entry point for the payment creation flow. It deserializes the request body, performs initial validation, and then calls the core payment logic.

```rust
// crates/router/src/routes/payments.rs

#[instrument(skip_all, fields(flow = ?Flow::PaymentsCreate, payment_id))]
pub async fn payments_create(
    state: web::Data<app::AppState>,
    req: actix_web::HttpRequest,
    json_payload: web::Json<payment_types::PaymentsRequest>,
) -> impl Responder {
    // ...
    Box::pin(api::server_wrap(
        // ...
        |state, auth: auth::AuthenticationData, req, req_state| {
            // ...
            authorize_verify_select::<_>(
                payments::PaymentCreate,
                state,
                req_state,
                merchant_context,
                auth.profile_id,
                header_payload.clone(),
                req,
                api::AuthFlow::Client,
            )
        },
        // ...
    ))
    .await
}
```

## 3. Core Logic: `router/src/core/payments.rs`

The `payments_create` function calls `authorize_verify_select`, which in turn calls the `payments_operation_core` function in `crates/router/src/core/payments.rs`. This function is the heart of the payment processing logic and performs the following steps:

1.  **Validate Request:** It validates the incoming request data.
2.  **Get or Create Customer:** It retrieves or creates a customer based on the provided customer details.
3.  **Routing:** It performs routing to select the appropriate payment connector based on the routing rules defined for the merchant.
4.  **Call Connector Service:** It calls the `call_connector_service` function to interact with the selected payment connector.
5.  **Update Database:** It updates the `payment_intent` and `payment_attempt` tables with the payment status and other details.
6.  **Handle Webhooks:** It triggers webhooks to notify the merchant about the payment status.

```rust
// crates/router/src/core/payments.rs

#[instrument(skip_all, fields(payment_id, merchant_id))]
pub async fn payments_operation_core<F, Req, Op, FData, D>(
    // ...
) -> RouterResult<(D, Req, Option<domain::Customer>, Option<u16>, Option<u128>)>
where
    // ...
{
    // ...
    let connector = get_connector_choice(
        // ...
    )
    .await?;
    // ...
    let router_data = decide_unified_connector_service_call(
        // ...
    )
    .await?;
    // ...
}
```

## 4. Connector Integration: `hyperswitch_connectors/src/connectors/`

The `decide_unified_connector_service_call` function calls the `execute_connector_processing_step` function in `crates/router/src/services/api.rs`, which then calls the appropriate connector implementation in the `crates/hyperswitch_connectors/src/connectors/` directory.

Each connector implements the `ConnectorIntegration` trait, which defines a common interface for interacting with the connector. For example, the `stripe.rs` file contains the implementation for the Stripe connector.

```rust
// crates/hyperswitch_connectors/src/connectors/stripe.rs

impl ConnectorIntegration<Authorize, PaymentsAuthorizeData, PaymentsResponseData> for Stripe {
    fn get_url(
        // ...
    ) -> CustomResult<String, ConnectorError> {
        Ok(format!(
            "{}{}",
            self.base_url(connectors),
            "v1/payment_intents"
        ))
    }

    fn get_request_body(
        // ...
    ) -> CustomResult<RequestContent, ConnectorError> {
        // ...
    }

    fn handle_response(
        // ...
    ) -> CustomResult<PaymentsAuthorizeRouterData, ConnectorError> {
        // ...
    }
    // ...
}
```

This modular architecture allows Hyperswitch to easily support a wide range of payment connectors.
