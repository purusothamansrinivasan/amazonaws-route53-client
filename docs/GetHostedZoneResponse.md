

# GetHostedZoneResponse

A complex type that contain the response to a <code>GetHostedZone</code> request.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**hostedZone** | [**HostedZone**](HostedZone.md) | A complex type that contains general information about the specified hosted zone. |  |
|**delegationSet** | [**DelegationSet**](DelegationSet.md) | A complex type that lists the Amazon Route 53 name servers for the specified hosted zone. |  [optional] |
|**vpCs** | [**List&lt;VPC&gt;**](VPC.md) | A complex type that contains information about the VPCs that are associated with the specified hosted zone. |  [optional] |



