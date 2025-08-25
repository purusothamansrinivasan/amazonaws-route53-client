

# HostedZone

A complex type that contains general information about the hosted zone.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | The ID that Amazon Route 53 assigned to the hosted zone when you created it. |  |
|**name** | **String** | &lt;p&gt;The name of the domain. For public hosted zones, this is the name that you have registered with your DNS registrar.&lt;/p&gt; &lt;p&gt;For information about how to specify characters other than &lt;code&gt;a-z&lt;/code&gt;, &lt;code&gt;0-9&lt;/code&gt;, and &lt;code&gt;-&lt;/code&gt; (hyphen) and how to specify internationalized domain names, see &lt;a href&#x3D;\&quot;https://docs.aws.amazon.com/Route53/latest/APIReference/API_CreateHostedZone.html\&quot;&gt;CreateHostedZone&lt;/a&gt;.&lt;/p&gt; |  |
|**callerReference** | **String** | The value that you specified for &lt;code&gt;CallerReference&lt;/code&gt; when you created the hosted zone. |  |
|**config** | [**HostedZoneConfig**](HostedZoneConfig.md) | A complex type that includes the &lt;code&gt;Comment&lt;/code&gt; and &lt;code&gt;PrivateZone&lt;/code&gt; elements. If you omitted the &lt;code&gt;HostedZoneConfig&lt;/code&gt; and &lt;code&gt;Comment&lt;/code&gt; elements from the request, the &lt;code&gt;Config&lt;/code&gt; and &lt;code&gt;Comment&lt;/code&gt; elements don&#39;t appear in the response. |  [optional] |
|**resourceRecordSetCount** | **Integer** | The number of resource record sets in the hosted zone. |  [optional] |
|**linkedService** | [**LinkedService**](LinkedService.md) | If the hosted zone was created by another service, the service that created the hosted zone. When a hosted zone is created by another service, you can&#39;t edit or delete it using Route 53.  |  [optional] |



