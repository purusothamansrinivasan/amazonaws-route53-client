

# ListHealthChecksResponse

A complex type that contains the response to a <code>ListHealthChecks</code> request.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**healthChecks** | [**List&lt;HealthCheck&gt;**](HealthCheck.md) | A complex type that contains one &lt;code&gt;HealthCheck&lt;/code&gt; element for each health check that is associated with the current Amazon Web Services account. |  |
|**marker** | **String** | For the second and subsequent calls to &lt;code&gt;ListHealthChecks&lt;/code&gt;, &lt;code&gt;Marker&lt;/code&gt; is the value that you specified for the &lt;code&gt;marker&lt;/code&gt; parameter in the previous request. |  |
|**isTruncated** | **Boolean** | A flag that indicates whether there are more health checks to be listed. If the response was truncated, you can get the next group of health checks by submitting another &lt;code&gt;ListHealthChecks&lt;/code&gt; request and specifying the value of &lt;code&gt;NextMarker&lt;/code&gt; in the &lt;code&gt;marker&lt;/code&gt; parameter. |  |
|**nextMarker** | **String** | If &lt;code&gt;IsTruncated&lt;/code&gt; is &lt;code&gt;true&lt;/code&gt;, the value of &lt;code&gt;NextMarker&lt;/code&gt; identifies the first health check that Amazon Route 53 returns if you submit another &lt;code&gt;ListHealthChecks&lt;/code&gt; request and specify the value of &lt;code&gt;NextMarker&lt;/code&gt; in the &lt;code&gt;marker&lt;/code&gt; parameter. |  [optional] |
|**maxItems** | **String** | The value that you specified for the &lt;code&gt;maxitems&lt;/code&gt; parameter in the call to &lt;code&gt;ListHealthChecks&lt;/code&gt; that produced the current response. |  |



