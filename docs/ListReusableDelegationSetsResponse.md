

# ListReusableDelegationSetsResponse

A complex type that contains information about the reusable delegation sets that are associated with the current Amazon Web Services account.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**delegationSets** | [**List&lt;DelegationSet&gt;**](DelegationSet.md) | A complex type that contains one &lt;code&gt;DelegationSet&lt;/code&gt; element for each reusable delegation set that was created by the current Amazon Web Services account. |  |
|**marker** | **String** | For the second and subsequent calls to &lt;code&gt;ListReusableDelegationSets&lt;/code&gt;, &lt;code&gt;Marker&lt;/code&gt; is the value that you specified for the &lt;code&gt;marker&lt;/code&gt; parameter in the request that produced the current response. |  |
|**isTruncated** | **Boolean** | A flag that indicates whether there are more reusable delegation sets to be listed. |  |
|**nextMarker** | **String** | If &lt;code&gt;IsTruncated&lt;/code&gt; is &lt;code&gt;true&lt;/code&gt;, the value of &lt;code&gt;NextMarker&lt;/code&gt; identifies the next reusable delegation set that Amazon Route 53 will return if you submit another &lt;code&gt;ListReusableDelegationSets&lt;/code&gt; request and specify the value of &lt;code&gt;NextMarker&lt;/code&gt; in the &lt;code&gt;marker&lt;/code&gt; parameter. |  [optional] |
|**maxItems** | **String** | The value that you specified for the &lt;code&gt;maxitems&lt;/code&gt; parameter in the call to &lt;code&gt;ListReusableDelegationSets&lt;/code&gt; that produced the current response. |  |



