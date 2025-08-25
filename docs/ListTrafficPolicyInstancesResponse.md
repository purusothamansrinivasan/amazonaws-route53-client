

# ListTrafficPolicyInstancesResponse

A complex type that contains the response information for the request.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**trafficPolicyInstances** | [**List&lt;TrafficPolicyInstance&gt;**](TrafficPolicyInstance.md) | A list that contains one &lt;code&gt;TrafficPolicyInstance&lt;/code&gt; element for each traffic policy instance that matches the elements in the request. |  |
|**hostedZoneIdMarker** | **String** | If &lt;code&gt;IsTruncated&lt;/code&gt; is &lt;code&gt;true&lt;/code&gt;, &lt;code&gt;HostedZoneIdMarker&lt;/code&gt; is the ID of the hosted zone of the first traffic policy instance that Route 53 will return if you submit another &lt;code&gt;ListTrafficPolicyInstances&lt;/code&gt; request.  |  [optional] |
|**trafficPolicyInstanceNameMarker** | **String** | If &lt;code&gt;IsTruncated&lt;/code&gt; is &lt;code&gt;true&lt;/code&gt;, &lt;code&gt;TrafficPolicyInstanceNameMarker&lt;/code&gt; is the name of the first traffic policy instance that Route 53 will return if you submit another &lt;code&gt;ListTrafficPolicyInstances&lt;/code&gt; request.  |  [optional] |
|**trafficPolicyInstanceTypeMarker** | **RRType** | If &lt;code&gt;IsTruncated&lt;/code&gt; is &lt;code&gt;true&lt;/code&gt;, &lt;code&gt;TrafficPolicyInstanceTypeMarker&lt;/code&gt; is the DNS type of the resource record sets that are associated with the first traffic policy instance that Amazon Route 53 will return if you submit another &lt;code&gt;ListTrafficPolicyInstances&lt;/code&gt; request.  |  [optional] |
|**isTruncated** | **Boolean** | A flag that indicates whether there are more traffic policy instances to be listed. If the response was truncated, you can get more traffic policy instances by calling &lt;code&gt;ListTrafficPolicyInstances&lt;/code&gt; again and specifying the values of the &lt;code&gt;HostedZoneIdMarker&lt;/code&gt;, &lt;code&gt;TrafficPolicyInstanceNameMarker&lt;/code&gt;, and &lt;code&gt;TrafficPolicyInstanceTypeMarker&lt;/code&gt; in the corresponding request parameters. |  |
|**maxItems** | **String** | The value that you specified for the &lt;code&gt;MaxItems&lt;/code&gt; parameter in the call to &lt;code&gt;ListTrafficPolicyInstances&lt;/code&gt; that produced the current response. |  |



