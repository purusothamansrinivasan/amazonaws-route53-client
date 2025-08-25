

# HealthCheckObservation

A complex type that contains the last failure reason as reported by one Amazon Route 53 health checker.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**region** | **HealthCheckRegion** | The region of the Amazon Route 53 health checker that provided the status in &lt;code&gt;StatusReport&lt;/code&gt;. |  [optional] |
|**ipAddress** | **String** | The IP address of the Amazon Route 53 health checker that provided the failure reason in &lt;code&gt;StatusReport&lt;/code&gt;. |  [optional] |
|**statusReport** | [**StatusReport**](StatusReport.md) | A complex type that contains the last failure reason as reported by one Amazon Route 53 health checker and the time of the failed health check. |  [optional] |



