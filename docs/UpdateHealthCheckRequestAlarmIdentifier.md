

# UpdateHealthCheckRequestAlarmIdentifier

A complex type that identifies the CloudWatch alarm that you want Amazon Route 53 health checkers to use to determine whether the specified health check is healthy.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**region** | **CloudWatchRegion** | &lt;p&gt;For the CloudWatch alarm that you want Route 53 health checkers to use to determine whether this health check is healthy, the region that the alarm was created in.&lt;/p&gt; &lt;p&gt;For the current list of CloudWatch regions, see &lt;a href&#x3D;\&quot;https://docs.aws.amazon.com/general/latest/gr/cw_region.html\&quot;&gt;Amazon CloudWatch endpoints and quotas&lt;/a&gt; in the &lt;i&gt;Amazon Web Services General Reference&lt;/i&gt;.&lt;/p&gt; |  [optional] |
|**name** | **String** | &lt;p&gt;The name of the CloudWatch alarm that you want Amazon Route 53 health checkers to use to determine whether this health check is healthy.&lt;/p&gt; &lt;note&gt; &lt;p&gt;Route 53 supports CloudWatch alarms with the following features:&lt;/p&gt; &lt;ul&gt; &lt;li&gt; &lt;p&gt;Standard-resolution metrics. High-resolution metrics aren&#39;t supported. For more information, see &lt;a href&#x3D;\&quot;https://docs.aws.amazon.com/AmazonCloudWatch/latest/DeveloperGuide/publishingMetrics.html#high-resolution-metrics\&quot;&gt;High-Resolution Metrics&lt;/a&gt; in the &lt;i&gt;Amazon CloudWatch User Guide&lt;/i&gt;.&lt;/p&gt; &lt;/li&gt; &lt;li&gt; &lt;p&gt;Statistics: Average, Minimum, Maximum, Sum, and SampleCount. Extended statistics aren&#39;t supported.&lt;/p&gt; &lt;/li&gt; &lt;/ul&gt; &lt;/note&gt; |  [optional] |



