

# HostedZoneLimit

A complex type that contains the type of limit that you specified in the request and the current value for that limit.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**type** | **HostedZoneLimitType** | &lt;p&gt;The limit that you requested. Valid values include the following:&lt;/p&gt; &lt;ul&gt; &lt;li&gt; &lt;p&gt; &lt;b&gt;MAX_RRSETS_BY_ZONE&lt;/b&gt;: The maximum number of records that you can create in the specified hosted zone.&lt;/p&gt; &lt;/li&gt; &lt;li&gt; &lt;p&gt; &lt;b&gt;MAX_VPCS_ASSOCIATED_BY_ZONE&lt;/b&gt;: The maximum number of Amazon VPCs that you can associate with the specified private hosted zone.&lt;/p&gt; &lt;/li&gt; &lt;/ul&gt; |  |
|**value** | **Integer** | The current value for the limit that is specified by &lt;code&gt;Type&lt;/code&gt;. |  |



