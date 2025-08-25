

# HostedZoneSummary

In the response to a <code>ListHostedZonesByVPC</code> request, the <code>HostedZoneSummaries</code> element contains one <code>HostedZoneSummary</code> element for each hosted zone that the specified Amazon VPC is associated with. Each <code>HostedZoneSummary</code> element contains the hosted zone name and ID, and information about who owns the hosted zone.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**hostedZoneId** | **String** | The Route 53 hosted zone ID of a private hosted zone that the specified VPC is associated with. |  |
|**name** | **String** | The name of the private hosted zone, such as &lt;code&gt;example.com&lt;/code&gt;. |  |
|**owner** | [**HostedZoneOwner**](HostedZoneOwner.md) | The owner of a private hosted zone that the specified VPC is associated with. The owner can be either an Amazon Web Services account or an Amazon Web Services service. |  |



