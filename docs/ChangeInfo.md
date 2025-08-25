

# ChangeInfo

A complex type that describes change information about changes made to your hosted zone.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | This element contains an ID that you use when performing a &lt;a href&#x3D;\&quot;https://docs.aws.amazon.com/Route53/latest/APIReference/API_GetChange.html\&quot;&gt;GetChange&lt;/a&gt; action to get detailed information about the change. |  |
|**status** | **ChangeStatus** | The current state of the request. &lt;code&gt;PENDING&lt;/code&gt; indicates that this request has not yet been applied to all Amazon Route 53 DNS servers. |  |
|**submittedAt** | **OffsetDateTime** | The date and time that the change request was submitted in &lt;a href&#x3D;\&quot;https://en.wikipedia.org/wiki/ISO_8601\&quot;&gt;ISO 8601 format&lt;/a&gt; and Coordinated Universal Time (UTC). For example, the value &lt;code&gt;2017-03-27T17:48:16.751Z&lt;/code&gt; represents March 27, 2017 at 17:48:16.751 UTC. |  |
|**comment** | **String** | A comment you can provide. |  [optional] |



