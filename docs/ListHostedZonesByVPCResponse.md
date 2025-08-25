

# ListHostedZonesByVPCResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**hostedZoneSummaries** | [**List&lt;HostedZoneSummary&gt;**](HostedZoneSummary.md) | A list that contains one &lt;code&gt;HostedZoneSummary&lt;/code&gt; element for each hosted zone that the specified Amazon VPC is associated with. Each &lt;code&gt;HostedZoneSummary&lt;/code&gt; element contains the hosted zone name and ID, and information about who owns the hosted zone. |  |
|**maxItems** | **String** | The value that you specified for &lt;code&gt;MaxItems&lt;/code&gt; in the most recent &lt;code&gt;ListHostedZonesByVPC&lt;/code&gt; request. |  |
|**nextToken** | **String** | The value that you will use for &lt;code&gt;NextToken&lt;/code&gt; in the next &lt;code&gt;ListHostedZonesByVPC&lt;/code&gt; request. |  [optional] |



