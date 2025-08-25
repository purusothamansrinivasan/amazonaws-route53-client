

# ListTrafficPoliciesResponse

A complex type that contains the response information for the request.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**trafficPolicySummaries** | [**List&lt;TrafficPolicySummary&gt;**](TrafficPolicySummary.md) | A list that contains one &lt;code&gt;TrafficPolicySummary&lt;/code&gt; element for each traffic policy that was created by the current Amazon Web Services account. |  |
|**isTruncated** | **Boolean** | A flag that indicates whether there are more traffic policies to be listed. If the response was truncated, you can get the next group of traffic policies by submitting another &lt;code&gt;ListTrafficPolicies&lt;/code&gt; request and specifying the value of &lt;code&gt;TrafficPolicyIdMarker&lt;/code&gt; in the &lt;code&gt;TrafficPolicyIdMarker&lt;/code&gt; request parameter. |  |
|**trafficPolicyIdMarker** | **String** | If the value of &lt;code&gt;IsTruncated&lt;/code&gt; is &lt;code&gt;true&lt;/code&gt;, &lt;code&gt;TrafficPolicyIdMarker&lt;/code&gt; is the ID of the first traffic policy in the next group of &lt;code&gt;MaxItems&lt;/code&gt; traffic policies. |  |
|**maxItems** | **String** | The value that you specified for the &lt;code&gt;MaxItems&lt;/code&gt; parameter in the &lt;code&gt;ListTrafficPolicies&lt;/code&gt; request that produced the current response. |  |



