

# GetAccountLimitResponse

A complex type that contains the requested limit. 

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**limit** | [**AccountLimit**](AccountLimit.md) | The current setting for the specified limit. For example, if you specified &lt;code&gt;MAX_HEALTH_CHECKS_BY_OWNER&lt;/code&gt; for the value of &lt;code&gt;Type&lt;/code&gt; in the request, the value of &lt;code&gt;Limit&lt;/code&gt; is the maximum number of health checks that you can create using the current account. |  |
|**count** | **Integer** | The current number of entities that you have created of the specified type. For example, if you specified &lt;code&gt;MAX_HEALTH_CHECKS_BY_OWNER&lt;/code&gt; for the value of &lt;code&gt;Type&lt;/code&gt; in the request, the value of &lt;code&gt;Count&lt;/code&gt; is the current number of health checks that you have created using the current account. |  |



