## 1. Modify connector-template

go to "connector-template/mod.rs"

update (line 149 - 162 approx)

```rs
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

```rs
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
            connector_metadata: None,  // added this , you can modify as your need
        })
```




update (line 599 - 604 aprox)

```rs
static {{project-name | upcase}}_CONNECTOR_INFO: ConnectorInfo = ConnectorInfo {
    display_name: "{{project-name | downcase | pascal_case}}",
    description: "{{project-name | downcase | pascal_case}} connector",
    connector_type: enums::HyperswitchConnectorCategory::PaymentGateway,
};
```

to 


```rs
static {{project-name | upcase}}_CONNECTOR_INFO: ConnectorInfo = ConnectorInfo {
    display_name: "{{project-name | downcase | pascal_case}}",
    description: "{{project-name | downcase | pascal_case}} connector",
    connector_type: enums::HyperswitchConnectorCategory::PaymentGateway,
    integration_status: enums::ConnectorIntegrationStatus::Sandbox, // added this , you can modify as your need
};
```


## Create a Connector
From the root of the project, generate a new connector by running the following command. Use a single-word name for your `ConnectorName`:

```bash
sh scripts/add_connector.sh <ConnectorName> <ConnectorBaseUrl>
```

When you run the script, you should see that some files were created

```bash
# Done! New project created /absolute/path/hyperswitch/crates/hyperswitch_connectors/src/connectors/connectorname
```

> ⚠️ **Warning**  
> Don’t be alarmed if you see test failures at this stage.  
> Tests haven’t been implemented for your new connector yet, so failures are expected.  
> You can safely ignore output like this:
>
> ```bash
> test result: FAILED. 0 passed; 20 failed; 0 ignored; 0 measured; 1759 filtered out; finished in 0.10s
> ```
> You can also ignore GRPC errors too.

## Test the connection 
Once you've successfully created your connector using the `add_connector.sh` script, you can verify the integration by starting the Hyperswitch Router Service:

```bash
cargo r
```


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

If all is well then go to next Add_Connector.md