
# Billwerk Request Flow

This document explains the request flow for the Billwerk gateway in Hyperswitch.

## Overview

The Billwerk connector in Hyperswitch is responsible for processing payments through the Billwerk payment gateway. It implements the `Connector` trait, which defines the common interface for all connectors in Hyperswitch.

The request flow for the Billwerk connector can be broken down into the following steps:

1.  **Request comes to Hyperswitch:** A merchant initiates a payment request to the Hyperswitch API.
2.  **Routing:** Hyperswitch's routing engine determines that the payment should be processed by the Billwerk connector.
3.  **Connector method is called:** The appropriate method of the `Billwerk` connector is called, depending on the type of payment flow. For example, if the merchant is authorizing a payment, the `authorize` method is called.
4.  **Request is built:** The `build_request` method is called to construct the request to be sent to the Billwerk API. This method does the following:
    *   Gets the URL for the Billwerk API endpoint.
    *   Gets the headers for the request, including the API key.
    *   Gets the request body, which is a JSON payload containing the payment details.
5.  **Request is sent to Billwerk:** The request is sent to the Billwerk API.
6.  **Response is handled:** The `handle_response` method is called to handle the response from the Billwerk API. This method does the following:
    *   Parses the response from the Billwerk API.
    *   Maps the response to the Hyperswitch's internal data structures.
    *   Returns the response to the Hyperswitch core.
7.  **Response is sent to the merchant:** Hyperswitch sends the response to the merchant.

## Code Structure

The core logic for the Billwerk connector is located in the following files:

*   `crates/hyperswitch_connectors/src/connectors/billwerk.rs`: This file contains the main implementation of the Billwerk connector, including the implementation of the `Connector` trait and the different payment flows.
*   `crates/hyperswitch_connectors/src/connectors/billwerk/transformers.rs`: This file contains the data structures and transformations for the Billwerk API.
*   `crates/router/tests/connectors/billwerk.rs`: This file contains the tests for the Billwerk connector.

## How the `billwerk.rs` functions are triggered

The `billwerk.rs` file doesn't have a traditional "main" function that's executed directly. Instead, its functions are called through a system of traits and dynamic dispatch. Here's the chain of events:

1.  **`crates/router/src/routes/payments.rs` (The Entry Point):**
    *   This file defines the API endpoints for payments. For example, the `/payments/create` endpoint is defined here.
    *   When a request comes to this endpoint, the `payments_create` function is called.
    *   This function then calls the `core_payments_create` function in `crates/router/src/core/payments.rs`.

2.  **`crates/router/src/core/payments.rs` (The Core Logic):**
    *   This file contains the core logic for processing payments.
    *   The `core_payments_create` function determines the payment flow and the connector to be used.
    *   It then calls the `make_connector_payment` function in the same file.

3.  **`crates/router/src/core/payments.rs` -> `make_connector_payment`:**
    *   This function is responsible for calling the appropriate method on the connector.
    *   It uses a `match` statement on the `api_enums::Connector` enum to determine which connector to use.
    *   For the Billwerk connector, it will call the `authorize` method on the `Billwerk` struct.

4.  **`crates/router/srcs/types/api/connector_mapping.rs`:**
    *   This file maps the `api_enums::Connector` enum to the actual connector implementation.
    *   For example, it maps `api_enums::Connector::Billwerk` to the `Billwerk` struct in `crates/hyperswitch_connectors/src/connectors/billwerk.rs`.

5.  **Dynamic Dispatch:**
    *   The router core uses dynamic dispatch to call the appropriate method on the connector. This means that the exact method to be called is determined at runtime, based on the type of the connector.
    *   This is achieved through the use of traits. The `Billwerk` struct implements the `Connector` trait, which defines the `authorize` method. The router core has a trait object of type `dyn Connector`, and it calls the `authorize` method on this trait object.


## Detailed Flow

Here's a more detailed look at the request flow for a typical payment authorization:

1.  **`authorize` method is called:** The `authorize` method of the `Billwerk` connector is called.
2.  **`build_request`:** The `build_request` method is called to construct the request to be sent to the Billwerk API.
    *   The `get_url` method is called to get the URL for the Billwerk API endpoint.
    *   The `get_headers` method is called to get the headers for the request, including the API key.
    *   The `get_request_body` method is called to get the request body, which is a JSON payload containing the payment details. The `transformers.rs` file defines the data structures that are used to serialize the JSON payload.
3.  **`handle_response`:** The `handle_response` method is called to handle the response from the Billwerk API.
    *   The response from the Billwerk API is parsed into the data structures defined in the `transformers.rs` file.
    *   The response is mapped to the Hyperswitch's internal data structures.
    *   The response is returned to the Hyperswitch core.

## Error Handling

The `build_error_response` method is used to handle errors that occur during the request flow. This method parses the error response from the Billwerk API and maps it to the Hyperswitch's internal error format.
