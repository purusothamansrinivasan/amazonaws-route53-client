

# ListQueryLoggingConfigsResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**queryLoggingConfigs** | [**List&lt;QueryLoggingConfig&gt;**](QueryLoggingConfig.md) | An array that contains one &lt;a href&#x3D;\&quot;https://docs.aws.amazon.com/Route53/latest/APIReference/API_QueryLoggingConfig.html\&quot;&gt;QueryLoggingConfig&lt;/a&gt; element for each configuration for DNS query logging that is associated with the current Amazon Web Services account. |  |
|**nextToken** | **String** | &lt;p&gt;If a response includes the last of the query logging configurations that are associated with the current Amazon Web Services account, &lt;code&gt;NextToken&lt;/code&gt; doesn&#39;t appear in the response.&lt;/p&gt; &lt;p&gt;If a response doesn&#39;t include the last of the configurations, you can get more configurations by submitting another &lt;a href&#x3D;\&quot;https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListQueryLoggingConfigs.html\&quot;&gt;ListQueryLoggingConfigs&lt;/a&gt; request. Get the value of &lt;code&gt;NextToken&lt;/code&gt; that Amazon Route 53 returned in the previous response and include it in &lt;code&gt;NextToken&lt;/code&gt; in the next request.&lt;/p&gt; |  [optional] |



