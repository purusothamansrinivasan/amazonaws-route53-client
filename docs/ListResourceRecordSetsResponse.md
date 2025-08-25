

# ListResourceRecordSetsResponse

A complex type that contains list information for the resource record set.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**resourceRecordSets** | [**List&lt;ResourceRecordSet&gt;**](ResourceRecordSet.md) | Information about multiple resource record sets. |  |
|**isTruncated** | **Boolean** | A flag that indicates whether more resource record sets remain to be listed. If your results were truncated, you can make a follow-up pagination request by using the &lt;code&gt;NextRecordName&lt;/code&gt; element. |  |
|**nextRecordName** | **String** | &lt;p&gt;If the results were truncated, the name of the next record in the list.&lt;/p&gt; &lt;p&gt;This element is present only if &lt;code&gt;IsTruncated&lt;/code&gt; is true. &lt;/p&gt; |  [optional] |
|**nextRecordType** | **RRType** | &lt;p&gt;If the results were truncated, the type of the next record in the list.&lt;/p&gt; &lt;p&gt;This element is present only if &lt;code&gt;IsTruncated&lt;/code&gt; is true. &lt;/p&gt; |  [optional] |
|**nextRecordIdentifier** | **String** | &lt;p&gt; &lt;i&gt;Resource record sets that have a routing policy other than simple:&lt;/i&gt; If results were truncated for a given DNS name and type, the value of &lt;code&gt;SetIdentifier&lt;/code&gt; for the next resource record set that has the current DNS name and type.&lt;/p&gt; &lt;p&gt;For information about routing policies, see &lt;a href&#x3D;\&quot;https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html\&quot;&gt;Choosing a Routing Policy&lt;/a&gt; in the &lt;i&gt;Amazon Route 53 Developer Guide&lt;/i&gt;.&lt;/p&gt; |  [optional] |
|**maxItems** | **String** | The maximum number of records you requested. |  |



