

# GetHostedZoneLimitResponse

A complex type that contains the requested limit. 

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**limit** | [**HostedZoneLimit**](HostedZoneLimit.md) | The current setting for the specified limit. For example, if you specified &lt;code&gt;MAX_RRSETS_BY_ZONE&lt;/code&gt; for the value of &lt;code&gt;Type&lt;/code&gt; in the request, the value of &lt;code&gt;Limit&lt;/code&gt; is the maximum number of records that you can create in the specified hosted zone. |  |
|**count** | **Integer** | The current number of entities that you have created of the specified type. For example, if you specified &lt;code&gt;MAX_RRSETS_BY_ZONE&lt;/code&gt; for the value of &lt;code&gt;Type&lt;/code&gt; in the request, the value of &lt;code&gt;Count&lt;/code&gt; is the current number of records that you have created in the specified hosted zone. |  |



