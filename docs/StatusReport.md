

# StatusReport

A complex type that contains the status that one Amazon Route 53 health checker reports and the time of the health check.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**status** | **String** | A description of the status of the health check endpoint as reported by one of the Amazon Route 53 health checkers. |  [optional] |
|**checkedTime** | **OffsetDateTime** | The date and time that the health checker performed the health check in &lt;a href&#x3D;\&quot;https://en.wikipedia.org/wiki/ISO_8601\&quot;&gt;ISO 8601 format&lt;/a&gt; and Coordinated Universal Time (UTC). For example, the value &lt;code&gt;2017-03-27T17:48:16.751Z&lt;/code&gt; represents March 27, 2017 at 17:48:16.751 UTC. |  [optional] |



