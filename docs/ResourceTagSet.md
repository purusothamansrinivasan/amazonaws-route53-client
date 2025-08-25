

# ResourceTagSet

A complex type containing a resource and its associated tags.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**resourceType** | **TagResourceType** | &lt;p&gt;The type of the resource.&lt;/p&gt; &lt;ul&gt; &lt;li&gt; &lt;p&gt;The resource type for health checks is &lt;code&gt;healthcheck&lt;/code&gt;.&lt;/p&gt; &lt;/li&gt; &lt;li&gt; &lt;p&gt;The resource type for hosted zones is &lt;code&gt;hostedzone&lt;/code&gt;.&lt;/p&gt; &lt;/li&gt; &lt;/ul&gt; |  [optional] |
|**resourceId** | **String** | The ID for the specified resource. |  [optional] |
|**tags** | [**List&lt;Tag&gt;**](Tag.md) | The tags associated with the specified resource. |  [optional] |



