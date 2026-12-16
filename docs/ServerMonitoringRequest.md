# ServerMonitoringRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** | Email the account when this server stops unexpectedly or its host stops responding. Free. | 
**cpu_percent** | Option<**i32**> | Email when CPU usage stays above this percent for 10 minutes. Null turns it off. | [optional]
**ram_percent** | Option<**i32**> | Email when memory usage stays above this percent for 10 minutes. Null turns it off. | [optional]
**net_out_mbps** | Option<**i32**> | Email when outbound traffic stays above this many Mbps for 10 minutes. Null turns it off. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


