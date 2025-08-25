

# DelegationSet

A complex type that lists the name servers in a delegation set, as well as the <code>CallerReference</code> and the <code>ID</code> for the delegation set.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | The ID that Amazon Route 53 assigns to a reusable delegation set. |  [optional] |
|**callerReference** | **String** | The value that you specified for &lt;code&gt;CallerReference&lt;/code&gt; when you created the reusable delegation set. |  [optional] |
|**nameServers** | **List&lt;String&gt;** | A complex type that contains a list of the authoritative name servers for a hosted zone or for a reusable delegation set. |  |



