

# ListTrafficPolicyInstancesByHostedZoneResponse

A complex type that contains the response information for the request.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**trafficPolicyInstances** | [**List&lt;TrafficPolicyInstance&gt;**](TrafficPolicyInstance.md) | A list that contains one &lt;code&gt;TrafficPolicyInstance&lt;/code&gt; element for each traffic policy instance that matches the elements in the request.  |  |
|**trafficPolicyInstanceNameMarker** | **String** | If &lt;code&gt;IsTruncated&lt;/code&gt; is &lt;code&gt;true&lt;/code&gt;, &lt;code&gt;TrafficPolicyInstanceNameMarker&lt;/code&gt; is the name of the first traffic policy instance in the next group of traffic policy instances. |  [optional] |
|**trafficPolicyInstanceTypeMarker** | **RRType** | If &lt;code&gt;IsTruncated&lt;/code&gt; is true, &lt;code&gt;TrafficPolicyInstanceTypeMarker&lt;/code&gt; is the DNS type of the resource record sets that are associated with the first traffic policy instance in the next group of traffic policy instances. |  [optional] |
|**isTruncated** | **Boolean** | A flag that indicates whether there are more traffic policy instances to be listed. If the response was truncated, you can get the next group of traffic policy instances by submitting another &lt;code&gt;ListTrafficPolicyInstancesByHostedZone&lt;/code&gt; request and specifying the values of &lt;code&gt;HostedZoneIdMarker&lt;/code&gt;, &lt;code&gt;TrafficPolicyInstanceNameMarker&lt;/code&gt;, and &lt;code&gt;TrafficPolicyInstanceTypeMarker&lt;/code&gt; in the corresponding request parameters. |  |
|**maxItems** | **String** | The value that you specified for the &lt;code&gt;MaxItems&lt;/code&gt; parameter in the &lt;code&gt;ListTrafficPolicyInstancesByHostedZone&lt;/code&gt; request that produced the current response. |  |



