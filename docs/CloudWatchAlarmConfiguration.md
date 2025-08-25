

# CloudWatchAlarmConfiguration

A complex type that contains information about the CloudWatch alarm that Amazon Route 53 is monitoring for this health check.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**evaluationPeriods** | **Integer** | For the metric that the CloudWatch alarm is associated with, the number of periods that the metric is compared to the threshold. |  |
|**threshold** | **Double** | For the metric that the CloudWatch alarm is associated with, the value the metric is compared with. |  |
|**comparisonOperator** | **ComparisonOperator** | For the metric that the CloudWatch alarm is associated with, the arithmetic operation that is used for the comparison. |  |
|**period** | **Integer** | For the metric that the CloudWatch alarm is associated with, the duration of one evaluation period in seconds. |  |
|**metricName** | **String** | The name of the CloudWatch metric that the alarm is associated with. |  |
|**namespace** | **String** | The namespace of the metric that the alarm is associated with. For more information, see &lt;a href&#x3D;\&quot;https://docs.aws.amazon.com/AmazonCloudWatch/latest/DeveloperGuide/CW_Support_For_AWS.html\&quot;&gt;Amazon CloudWatch Namespaces, Dimensions, and Metrics Reference&lt;/a&gt; in the &lt;i&gt;Amazon CloudWatch User Guide&lt;/i&gt;. |  |
|**statistic** | **Statistic** | For the metric that the CloudWatch alarm is associated with, the statistic that is applied to the metric. |  |
|**dimensions** | [**List&lt;Dimension&gt;**](Dimension.md) | For the metric that the CloudWatch alarm is associated with, a complex type that contains information about the dimensions for the metric. For information, see &lt;a href&#x3D;\&quot;https://docs.aws.amazon.com/AmazonCloudWatch/latest/DeveloperGuide/CW_Support_For_AWS.html\&quot;&gt;Amazon CloudWatch Namespaces, Dimensions, and Metrics Reference&lt;/a&gt; in the &lt;i&gt;Amazon CloudWatch User Guide&lt;/i&gt;. |  [optional] |



