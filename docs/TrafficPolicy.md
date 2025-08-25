

# TrafficPolicy

A complex type that contains settings for a traffic policy.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | The ID that Amazon Route 53 assigned to a traffic policy when you created it. |  |
|**version** | **Integer** | The version number that Amazon Route 53 assigns to a traffic policy. For a new traffic policy, the value of &lt;code&gt;Version&lt;/code&gt; is always 1. |  |
|**name** | **String** | The name that you specified when you created the traffic policy. |  |
|**type** | **RRType** | The DNS type of the resource record sets that Amazon Route 53 creates when you use a traffic policy to create a traffic policy instance. |  |
|**document** | **String** | The definition of a traffic policy in JSON format. You specify the JSON document to use for a new traffic policy in the &lt;code&gt;CreateTrafficPolicy&lt;/code&gt; request. For more information about the JSON format, see &lt;a href&#x3D;\&quot;https://docs.aws.amazon.com/Route53/latest/APIReference/api-policies-traffic-policy-document-format.html\&quot;&gt;Traffic Policy Document Format&lt;/a&gt;. |  |
|**comment** | **String** | The comment that you specify in the &lt;code&gt;CreateTrafficPolicy&lt;/code&gt; request, if any. |  [optional] |



