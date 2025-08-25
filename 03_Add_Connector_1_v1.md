# You do not need to read this, if you do not want to know how I go throug, directly go to:  [03_add_connector_1_v2.md](./03_add_connector_1_v2.md)


after successfull runnig hyper switch in local matchine 

### 1. I ran add connector command 

```
 sh scripts/add_connector.sh bkash https://tokenized.sandbox.bka.sh/v1.2.0-beta 
```

#### 1.1 found some errror in 

```
error[E0063]: missing field `connector_metadata` in initializer of `hyperswitch_domain_models::router_data::ErrorResponse`
   --> crates/hyperswitch_connectors/src/connectors/bkash.rs:146:12
    |
146 |         Ok(ErrorResponse {
    |            ^^^^^^^^^^^^^ missing `connector_metadata`

error[E0063]: missing field `integration_status` in initializer of `ConnectorInfo`
   --> crates/hyperswitch_connectors/src/connectors/bkash.rs:602:46
    |
602 | static BKASH_CONNECTOR_INFO: ConnectorInfo = ConnectorInfo {
    |                                              ^^^^^^^^^^^^^ missing `integration_status`

For more information about this error, try `rustc --explain E0063`.
error: could not compile `hyperswitch_connectors` (lib) due to 2 previous errors

```

```

error[E0063]: missing field `connector_metadata` in initializer of `hyperswitch_domain_models::router_data::ErrorResponse`
   --> crates/hyperswitch_connectors/src/connectors/bkash.rs:146:12
    |
146 |         Ok(ErrorResponse {
    |            ^^^^^^^^^^^^^ missing `connector_metadata`

error[E0063]: missing field `integration_status` in initializer of `ConnectorInfo`
   --> crates/hyperswitch_connectors/src/connectors/bkash.rs:602:46
    |
602 | static BKASH_CONNECTOR_INFO: ConnectorInfo = ConnectorInfo {
    |                                              ^^^^^^^^^^^^^ missing `integration_status`

   Compiling scheduler v0.1.0 (/Users/saeed/BS23/hyperswitch/crates/scheduler)
   Compiling analytics v0.1.0 (/Users/saeed/BS23/hyperswitch/crates/analytics)
   Compiling payment_methods v0.1.0 (/Users/saeed/BS23/hyperswitch/crates/payment_methods)
For more information about this error, try `rustc --explain E0063`.
error: could not compile `hyperswitch_connectors` (lib) due to 2 previous errors

```

Some line took my eye in cli 

```
For more information about this error, try `rustc --explain E0063`.
error: could not compile `hyperswitch_connectors` (lib) due to 2 previous errors
Update your credentials for bkash connector in crates/router/tests/connectors/sample_auth.toml
```

so I added 

```
[bkash]
app_key = "BkashAppKey"
app_secret =  "BkashAppSecret"
key1 = "username"
key2 = "password"
```

in file "crates/router/tests/connectors/sample_auth.toml"

### 2.  After all error I tried to see which files have changed 

```
saeed@MDs-Mac-mini hyperswitch % git status
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   config/config.example.toml
        modified:   config/deployments/integration_test.toml
        modified:   config/deployments/production.toml
        modified:   config/deployments/sandbox.toml
        modified:   config/development.toml
        modified:   config/docker_compose.toml
        modified:   crates/connector_configs/src/connector.rs
        modified:   crates/connector_configs/toml/development.toml
        modified:   crates/connector_configs/toml/production.toml
        modified:   crates/connector_configs/toml/sandbox.toml
        modified:   crates/hyperswitch_connectors/src/connectors.rs
        modified:   crates/hyperswitch_connectors/src/default_implementations.rs
        modified:   crates/hyperswitch_connectors/src/default_implementations_v2.rs
        modified:   crates/hyperswitch_domain_models/src/connector_endpoints.rs
        modified:   crates/router/src/connector.rs
        modified:   crates/router/tests/connectors/main.rs
        modified:   crates/test_utils/src/connector_auth.rs
        modified:   loadtest/config/development.toml
        modified:   scripts/add_connector.sh

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        crates/hyperswitch_connectors/src/connectors/bkash.rs
        crates/hyperswitch_connectors/src/connectors/bkash/
        crates/router/tests/connectors/bkash.rs

no changes added to commit (use "git add" and/or "git commit -a")
saeed@MDs-Mac-mini hyperswitch % 

```

lots of files ...

### 3. lets try to run it again and see what happens ...


again some errors. 

```
Error: I/O: Server shut down
╰╴at crates/router/src/bin/router.rs:47:9
saeed@MDs-Mac-mini hyperswitch % cargo run
   Compiling euclid v0.1.0 (/Users/saeed/BS23/hyperswitch/crates/euclid)
   Compiling router v0.2.0 (/Users/saeed/BS23/hyperswitch/crates/router)
   Compiling common_types v0.1.0 (/Users/saeed/BS23/hyperswitch/crates/common_types)
   Compiling api_models v0.1.0 (/Users/saeed/BS23/hyperswitch/crates/api_models)
   Compiling diesel_models v0.1.0 (/Users/saeed/BS23/hyperswitch/crates/diesel_models)
   Compiling hyperswitch_domain_models v0.1.0 (/Users/saeed/BS23/hyperswitch/crates/hyperswitch_domain_models)
   Compiling kgraph_utils v0.1.0 (/Users/saeed/BS23/hyperswitch/crates/kgraph_utils)
   Compiling pm_auth v0.1.0 (/Users/saeed/BS23/hyperswitch/crates/pm_auth)
   Compiling hyperswitch_interfaces v0.1.0 (/Users/saeed/BS23/hyperswitch/crates/hyperswitch_interfaces)
   Compiling storage_impl v0.1.0 (/Users/saeed/BS23/hyperswitch/crates/storage_impl)
   Compiling external_services v0.1.0 (/Users/saeed/BS23/hyperswitch/crates/external_services)
   Compiling hyperswitch_connectors v0.1.0 (/Users/saeed/BS23/hyperswitch/crates/hyperswitch_connectors)
error[E0063]: missing field `connector_metadata` in initializer of `hyperswitch_domain_models::router_data::ErrorResponse`
   --> crates/hyperswitch_connectors/src/connectors/bkash.rs:146:12
    |
146 |         Ok(ErrorResponse {
    |            ^^^^^^^^^^^^^ missing `connector_metadata`

error[E0063]: missing field `integration_status` in initializer of `ConnectorInfo`
   --> crates/hyperswitch_connectors/src/connectors/bkash.rs:602:46
    |
602 | static BKASH_CONNECTOR_INFO: ConnectorInfo = ConnectorInfo {
    |                                              ^^^^^^^^^^^^^ missing `integration_status`

   Compiling scheduler v0.1.0 (/Users/saeed/BS23/hyperswitch/crates/scheduler)
   Compiling analytics v0.1.0 (/Users/saeed/BS23/hyperswitch/crates/analytics)
   Compiling payment_methods v0.1.0 (/Users/saeed/BS23/hyperswitch/crates/payment_methods)
For more information about this error, try `rustc --explain E0063`.
error: could not compile `hyperswitch_connectors` (lib) due to 2 previous errors
```

they said it shouild run smoothly, but "kew kotha rakhe ni ..."


go to "crates/hyperswitch_connectors/src/connectors/bkash.rs"

update  line (145 to 160 approx)

```
        Ok(ErrorResponse {
            status_code: res.status_code,
            code: response.code,
            message: response.message,
            reason: response.reason,
            attempt_status: None,
            connector_transaction_id: None,
            network_advice_code: None,
            network_decline_code: None,
            network_error_message: None,
        })
```

to 
```
        Ok(ErrorResponse {
            status_code: res.status_code,
            code: response.code,
            message: response.message,
            reason: response.reason,
            attempt_status: None,
            connector_transaction_id: None,
            network_advice_code: None,
            network_decline_code: None,
            network_error_message: None,
        })
```

update line (145 to 160 approx)

```
static BKASH_CONNECTOR_INFO: ConnectorInfo = ConnectorInfo {
    display_name: "Bkash",
    description: "Bkash connector",
    connector_type: enums::HyperswitchConnectorCategory::PaymentGateway,
};
```

to 

```
static BKASH_CONNECTOR_INFO: ConnectorInfo = ConnectorInfo {
    display_name: "Bkash",
    description: "Bkash connector",
    connector_type: enums::HyperswitchConnectorCategory::PaymentGateway,
    integration_status: enums::ConnectorIntegrationStatus::Sandbox,
};
```

now it runs :) 

You can check the health of the server, running: 


```bash
# Test health endpoint
curl -X GET http://localhost:8080/health


# expected reply: 

# health is good%  

```

You can also check which servers are ready. Test the api: 

```bash
# Test health endpoint
curl -X GET http://localhost:8080/health/ready 

# expected reply:

# {"database":true,"redis":true,"analytics":true,"opensearch":false,"outgoing_request":true,"unified_connector_service":null}%
```