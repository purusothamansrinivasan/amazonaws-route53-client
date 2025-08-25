

# ListVPCAssociationAuthorizationsResponse

A complex type that contains the response information for the request.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**hostedZoneId** | **String** | The ID of the hosted zone that you can associate the listed VPCs with. |  |
|**nextToken** | **String** | When the response includes a &lt;code&gt;NextToken&lt;/code&gt; element, there are more VPCs that can be associated with the specified hosted zone. To get the next page of VPCs, submit another &lt;code&gt;ListVPCAssociationAuthorizations&lt;/code&gt; request, and include the value of the &lt;code&gt;NextToken&lt;/code&gt; element from the response in the &lt;code&gt;nexttoken&lt;/code&gt; request parameter. |  [optional] |
|**vpCs** | [**List&lt;VPC&gt;**](VPC.md) | The list of VPCs that are authorized to be associated with the specified hosted zone. |  |



