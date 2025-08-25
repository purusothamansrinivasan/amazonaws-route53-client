

# ListTrafficPolicyVersionsResponse

A complex type that contains the response information for the request.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**trafficPolicies** | [**List&lt;TrafficPolicy&gt;**](TrafficPolicy.md) | A list that contains one &lt;code&gt;TrafficPolicy&lt;/code&gt; element for each traffic policy version that is associated with the specified traffic policy. |  |
|**isTruncated** | **Boolean** | A flag that indicates whether there are more traffic policies to be listed. If the response was truncated, you can get the next group of traffic policies by submitting another &lt;code&gt;ListTrafficPolicyVersions&lt;/code&gt; request and specifying the value of &lt;code&gt;NextMarker&lt;/code&gt; in the &lt;code&gt;marker&lt;/code&gt; parameter. |  |
|**trafficPolicyVersionMarker** | **String** | &lt;p&gt;If &lt;code&gt;IsTruncated&lt;/code&gt; is &lt;code&gt;true&lt;/code&gt;, the value of &lt;code&gt;TrafficPolicyVersionMarker&lt;/code&gt; identifies the first traffic policy that Amazon Route 53 will return if you submit another request. Call &lt;code&gt;ListTrafficPolicyVersions&lt;/code&gt; again and specify the value of &lt;code&gt;TrafficPolicyVersionMarker&lt;/code&gt; in the &lt;code&gt;TrafficPolicyVersionMarker&lt;/code&gt; request parameter.&lt;/p&gt; &lt;p&gt;This element is present only if &lt;code&gt;IsTruncated&lt;/code&gt; is &lt;code&gt;true&lt;/code&gt;.&lt;/p&gt; |  |
|**maxItems** | **String** | The value that you specified for the &lt;code&gt;maxitems&lt;/code&gt; parameter in the &lt;code&gt;ListTrafficPolicyVersions&lt;/code&gt; request that produced the current response. |  |



