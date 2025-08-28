# Hyperswitch Request Flow

This document explains the request handling flow in Hyperswitch, from the moment a REST API call is made to the point where a response is sent back. This guide is intended for developers who have experience with other web frameworks and want to understand the architecture of Hyperswitch.

## 1. Entry Point: `router/src/bin/router.rs`

The main entry point of the Hyperswitch application is the `main` function in `crates/router/src/bin/router.rs`. This function is responsible for:

- Parsing command-line arguments.
- Loading the application configuration from a file (e.g., `development.toml`).
- Validating the configuration.
- Setting up the logger.
- Spawning a background thread for metrics collection.
- Starting the web server by calling `router::start_server(conf)`.

```rust
// crates/router/src/bin/router.rs

#[tokio::main]
async fn main() -> ApplicationResult<()> {
    // ...
    let conf = Settings::with_config_path(cmd_line.config_path)
        .expect("Unable to construct application configuration");
    // ...
    let server = Box::pin(router::start_server(conf))
        .await
        .expect("Failed to create the server");
    let _ = server.await;
    // ...
}
```

## 2. Server Initialization: `router/src/lib.rs`

The `router::start_server` function is defined in `crates/router/src/lib.rs`. This function is responsible for initializing the `actix-web` server and registering the routes.

- **`start_server` function:**
    - Creates an `AppState` which holds the application's state, including the configuration and a database connection pool.
    - Uses `actix_web::HttpServer::new` to create a new HTTP server.
    - The `mk_app` function is passed as a factory to the server, which means it will be called for each worker thread.
    - Binds the server to the configured host and port.
    - Starts the server.

```rust
// crates/router/src/lib.rs

pub async fn start_server(conf: settings::Settings<SecuredSecret>) -> ApplicationResult<Server> {
    // ...
    let state = Box::pin(AppState::new(conf, tx, api_client)).await;
    // ...
    let server_builder =
        actix_web::HttpServer::new(move || mk_app(state.clone(), request_body_limit))
            .bind((server.host.as_str(), server.port))?
            .workers(server.workers)
            .shutdown_timeout(server.shutdown_timeout);
    // ...
    let server = server_builder.run();
    // ...
    Ok(server)
}
```

- **`mk_app` function:**
    - This function is where the routes are defined.
    - It takes the `AppState` as input.
    - It creates a new `actix_web::App`.
    - It registers various services (routes) using `server_app.service(...)`. Each service corresponds to a specific API endpoint. For example, `routes::Payments::server(state.clone())` registers the payment-related routes.
    - It also registers middleware for logging, request ID generation, CORS, etc.

```rust
// crates/router/src/lib.rs

pub fn mk_app(
    state: AppState,
    request_body_limit: usize,
) -> actix_web::App<
    impl ServiceFactory<
        ServiceRequest,
        Config = (),
        Response = actix_web::dev::ServiceResponse<impl MessageBody>,
        Error = actix_web::Error,
        InitError = (),
    >,
> {
    let mut server_app = get_application_builder(request_body_limit, state.conf.cors.clone());

    // ...
    server_app = server_app
        .service(routes::Payments::server(state.clone()))
        .service(routes::Customers::server(state.clone()))
        // ...
    // ...
    server_app
}
```

## 3. Route Definition: `router/src/routes/app.rs`

The `routes` module (`crates/router/src/routes/`) contains the handlers for the different API endpoints. The `crates/router/src/routes/app.rs` file is where the routes are actually defined and associated with their respective handlers. This file defines a `server` function for each resource (e.g., `Payments`, `Refunds`, `MerchantAccount`, etc.). These `server` functions use `actix-web`'s `web::scope` to group related routes together and then define the specific routes using `web::resource` and the HTTP method macros (e.g., `web::get()`, `web::post()`).

For example, the `MerchantConnectorAccount` service is defined as follows:

```rust
// crates/router/src/routes/app.rs

#[cfg(all(any(feature = "olap", feature = "oltp"), feature = "v1"))]
impl MerchantConnectorAccount {
    pub fn server(state: AppState) -> Scope {
        let mut route = web::scope("/account").app_data(web::Data::new(state));

        #[cfg(feature = "olap")]
        {
            use super::admin::*;

            route = route
                .service(
                    web::resource("/connectors/verify")
                        .route(web::post().to(super::verify_connector::payment_connector_verify)),
                )
                .service(
                    web::resource("/{merchant_id}/connectors")
                        .route(web::post().to(connector_create))
                        .route(web::get().to(connector_list)),
                )
                .service(
                    web::resource("/{merchant_id}/connectors/{merchant_connector_id}")
                        .route(web::get().to(connector_retrieve))
                        .route(web::post().to(connector_update))
                        .route(web::delete().to(connector_delete)),
                );
        }
        #[cfg(feature = "oltp")]
        {
            route = route.service(
                web::resource("/payment_methods")
                    .route(web::get().to(payment_methods::list_payment_method_api)),
            );
        }
        route
    }
}
```

This code shows that:

- The base path for the `MerchantConnectorAccount` service is `/account`.
- The route for creating a connector is `/{merchant_id}/connectors`, and it handles `POST` requests with the `connector_create` function.

## 4. Route Handling: `router/src/routes/`

The `routes` module (`crates/router/src/routes/`) contains the handlers for the different API endpoints. For example, `crates/router/src/routes/payments.rs` defines the handlers for payment-related requests.

Each handler is an `async` function that takes the application state, the HTTP request, and a payload as input, and returns a response.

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
        flow,
        state,
        &req,
        payload,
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

The handler function typically calls `api::server_wrap`, which is a utility function that handles common tasks like authentication, logging, and error handling. The core business logic is passed as a closure to `api::server_wrap`.

## 5. Core Logic: `router/src/core/`

The `core` module (`crates/router/src/core/`) contains the main business logic of the application. For example, `crates/router/src/core/payments.rs` contains the logic for creating, confirming, and capturing payments.

The `payments_operation_core` function in `crates/router/src/core/payments.rs` is a generic function that orchestrates the payment flow. It performs the following steps:

- Validates the request.
- Retrieves or creates a customer.
- Performs routing to select a connector.
- Calls the connector service to process the payment.
- Updates the payment status in the database.
- Handles webhooks and other post-processing steps.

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
        &operation,
        state,
        &req,
        merchant_context,
        &business_profile,
        &mut payment_data,
        eligible_connectors,
        mandate_type,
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

## 6. Connector Integration: `hyperswitch_connectors/src/connectors/`

The `hyperswitch_connectors` crate contains the implementations for the different payment connectors. Each connector implements the `ConnectorIntegration` trait, which defines a common interface for interacting with the connector.

For example, `crates/hyperswitch_connectors/src/connectors/stripe.rs` implements the `ConnectorIntegration` trait for the Stripe connector. It defines how to:

- Build the request for the Stripe API.
- Handle the response from the Stripe API.
- Handle errors from the Stripe API.

```rust
// crates/hyperswitch_connectors/src/connectors/stripe.rs

impl<Flow, Request, Response> ConnectorCommonExt<Flow, Request, Response> for Stripe
where
    Self: ConnectorIntegration<Flow, Request, Response>,
{
    fn build_headers(
        &self,
        req: &RouterData<Flow, Request, Response>,
        _connectors: &Connectors,
    ) -> CustomResult<Vec<(String, Maskable<String>)>, ConnectorError> {
        // ...
    }
}

impl ConnectorIntegration<Authorize, PaymentsAuthorizeData, PaymentsResponseData> for Stripe {
    fn get_url(
        &self,
        _req: &PaymentsAuthorizeRouterData,
        connectors: &Connectors,
    ) -> CustomResult<String, ConnectorError> {
        Ok(format!(
            "{}{}",
            self.base_url(connectors),
            "v1/payment_intents"
        ))
    }

    fn get_request_body(
        &self,
        req: &PaymentsAuthorizeRouterData,
        _connectors: &Connectors,
    ) -> CustomResult<RequestContent, ConnectorError> {
        // ...
    }

    fn handle_response(
        &self,
        data: &PaymentsAuthorizeRouterData,
        event_builder: Option<&mut ConnectorEvent>,
        res: Response,
    ) -> CustomResult<PaymentsAuthorizeRouterData, ConnectorError> {
        // ...
    }
    // ...
}
```

## 7. External Service Communication: `router/src/services/api.rs`

The `services::api` module (`crates/router/src/services/api.rs`) is responsible for making the actual API calls to the external services. The `execute_connector_processing_step` function in this module is the one that builds the request, sends it to the connector, and handles the response.

```rust
// crates/router/src/services/api.rs

pub async fn execute_connector_processing_step<
    // ...
>(
    // ...
) -> CustomResult<types::RouterData<T, Req, Resp>, errors::ConnectorError>
where
    // ...
{
    // ...
    let connector_request = match connector_request {
        Some(connector_request) => Some(connector_request),
        None => connector_integration
            .build_request(req, &state.conf.connectors)
            // ...
            ?,
    };

    match connector_request {
        Some(request) => {
            // ...
            let response =
                call_connector_api(state, request, "execute_connector_processing_step")
                    .await;
            // ...
        }
        None => Ok(router_data),
    }
}
```

This flow allows Hyperswitch to have a modular and extensible architecture. Each part of the request handling process is clearly separated, making it easy to add new features, connectors, or to modify existing functionality.