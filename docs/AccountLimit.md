

# AccountLimit

A complex type that contains the type of limit that you specified in the request and the current value for that limit.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**type** | **AccountLimitType** | &lt;p&gt;The limit that you requested. Valid values include the following:&lt;/p&gt; &lt;ul&gt; &lt;li&gt; &lt;p&gt; &lt;b&gt;MAX_HEALTH_CHECKS_BY_OWNER&lt;/b&gt;: The maximum number of health checks that you can create using the current account.&lt;/p&gt; &lt;/li&gt; &lt;li&gt; &lt;p&gt; &lt;b&gt;MAX_HOSTED_ZONES_BY_OWNER&lt;/b&gt;: The maximum number of hosted zones that you can create using the current account.&lt;/p&gt; &lt;/li&gt; &lt;li&gt; &lt;p&gt; &lt;b&gt;MAX_REUSABLE_DELEGATION_SETS_BY_OWNER&lt;/b&gt;: The maximum number of reusable delegation sets that you can create using the current account.&lt;/p&gt; &lt;/li&gt; &lt;li&gt; &lt;p&gt; &lt;b&gt;MAX_TRAFFIC_POLICIES_BY_OWNER&lt;/b&gt;: The maximum number of traffic policies that you can create using the current account.&lt;/p&gt; &lt;/li&gt; &lt;li&gt; &lt;p&gt; &lt;b&gt;MAX_TRAFFIC_POLICY_INSTANCES_BY_OWNER&lt;/b&gt;: The maximum number of traffic policy instances that you can create using the current account. (Traffic policy instances are referred to as traffic flow policy records in the Amazon Route 53 console.)&lt;/p&gt; &lt;/li&gt; &lt;/ul&gt; |  |
|**value** | **Integer** | The current value for the limit that is specified by &lt;a href&#x3D;\&quot;https://docs.aws.amazon.com/Route53/latest/APIReference/API_AccountLimit.html#Route53-Type-AccountLimit-Type\&quot;&gt;Type&lt;/a&gt;. |  |



