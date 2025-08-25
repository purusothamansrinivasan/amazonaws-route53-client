

# HealthCheck

A complex type that contains information about one health check that is associated with the current Amazon Web Services account.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | The identifier that Amazon Route 53 assigned to the health check when you created it. When you add or update a resource record set, you use this value to specify which health check to use. The value can be up to 64 characters long.  |  |
|**callerReference** | **String** | A unique string that you specified when you created the health check. |  |
|**linkedService** | [**LinkedService**](LinkedService.md) | If the health check was created by another service, the service that created the health check. When a health check is created by another service, you can&#39;t edit or delete it using Amazon Route 53.  |  [optional] |
|**healthCheckConfig** | [**HealthCheckConfig**](HealthCheckConfig.md) | A complex type that contains detailed information about one health check. |  |
|**healthCheckVersion** | **Integer** | The version of the health check. You can optionally pass this value in a call to &lt;code&gt;UpdateHealthCheck&lt;/code&gt; to prevent overwriting another change to the health check. |  |
|**cloudWatchAlarmConfiguration** | [**CloudWatchAlarmConfiguration**](CloudWatchAlarmConfiguration.md) | A complex type that contains information about the CloudWatch alarm that Amazon Route 53 is monitoring for this health check. |  [optional] |



