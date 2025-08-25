

# TrafficPolicyInstance

A complex type that contains settings for the new traffic policy instance.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | The ID that Amazon Route 53 assigned to the new traffic policy instance. |  |
|**hostedZoneId** | **String** | The ID of the hosted zone that Amazon Route 53 created resource record sets in. |  |
|**name** | **String** | The DNS name, such as www.example.com, for which Amazon Route 53 responds to queries by using the resource record sets that are associated with this traffic policy instance.  |  |
|**TTL** | **Integer** | The TTL that Amazon Route 53 assigned to all of the resource record sets that it created in the specified hosted zone. |  |
|**state** | **String** | &lt;p&gt;The value of &lt;code&gt;State&lt;/code&gt; is one of the following values:&lt;/p&gt; &lt;dl&gt; &lt;dt&gt;Applied&lt;/dt&gt; &lt;dd&gt; &lt;p&gt;Amazon Route 53 has finished creating resource record sets, and changes have propagated to all Route 53 edge locations.&lt;/p&gt; &lt;/dd&gt; &lt;dt&gt;Creating&lt;/dt&gt; &lt;dd&gt; &lt;p&gt;Route 53 is creating the resource record sets. Use &lt;code&gt;GetTrafficPolicyInstance&lt;/code&gt; to confirm that the &lt;code&gt;CreateTrafficPolicyInstance&lt;/code&gt; request completed successfully.&lt;/p&gt; &lt;/dd&gt; &lt;dt&gt;Failed&lt;/dt&gt; &lt;dd&gt; &lt;p&gt;Route 53 wasn&#39;t able to create or update the resource record sets. When the value of &lt;code&gt;State&lt;/code&gt; is &lt;code&gt;Failed&lt;/code&gt;, see &lt;code&gt;Message&lt;/code&gt; for an explanation of what caused the request to fail.&lt;/p&gt; &lt;/dd&gt; &lt;/dl&gt; |  |
|**message** | **String** | If &lt;code&gt;State&lt;/code&gt; is &lt;code&gt;Failed&lt;/code&gt;, an explanation of the reason for the failure. If &lt;code&gt;State&lt;/code&gt; is another value, &lt;code&gt;Message&lt;/code&gt; is empty. |  |
|**trafficPolicyId** | **String** | The ID of the traffic policy that Amazon Route 53 used to create resource record sets in the specified hosted zone. |  |
|**trafficPolicyVersion** | **Integer** | The version of the traffic policy that Amazon Route 53 used to create resource record sets in the specified hosted zone. |  |
|**trafficPolicyType** | **RRType** | The DNS type that Amazon Route 53 assigned to all of the resource record sets that it created for this traffic policy instance.  |  |



