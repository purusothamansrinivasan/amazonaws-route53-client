

# Change

The information for each resource record set that you want to change.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**action** | **ChangeAction** | &lt;p&gt;The action to perform:&lt;/p&gt; &lt;ul&gt; &lt;li&gt; &lt;p&gt; &lt;code&gt;CREATE&lt;/code&gt;: Creates a resource record set that has the specified values.&lt;/p&gt; &lt;/li&gt; &lt;li&gt; &lt;p&gt; &lt;code&gt;DELETE&lt;/code&gt;: Deletes a existing resource record set.&lt;/p&gt; &lt;important&gt; &lt;p&gt;To delete the resource record set that is associated with a traffic policy instance, use &lt;a href&#x3D;\&quot;https://docs.aws.amazon.com/Route53/latest/APIReference/API_DeleteTrafficPolicyInstance.html\&quot;&gt;DeleteTrafficPolicyInstance&lt;/a&gt;. Amazon Route 53 will delete the resource record set automatically. If you delete the resource record set by using &lt;code&gt;ChangeResourceRecordSets&lt;/code&gt;, Route 53 doesn&#39;t automatically delete the traffic policy instance, and you&#39;ll continue to be charged for it even though it&#39;s no longer in use. &lt;/p&gt; &lt;/important&gt; &lt;/li&gt; &lt;li&gt; &lt;p&gt; &lt;code&gt;UPSERT&lt;/code&gt;: If a resource record set doesn&#39;t already exist, Route 53 creates it. If a resource record set does exist, Route 53 updates it with the values in the request.&lt;/p&gt; &lt;/li&gt; &lt;/ul&gt; |  |
|**resourceRecordSet** | [**ResourceRecordSet**](ResourceRecordSet.md) | Information about the resource record set to create, delete, or update. |  |



