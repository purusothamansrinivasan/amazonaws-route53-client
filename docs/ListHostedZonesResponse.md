

# ListHostedZonesResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**hostedZones** | [**List&lt;HostedZone&gt;**](HostedZone.md) | A complex type that contains general information about the hosted zone. |  |
|**marker** | **String** | For the second and subsequent calls to &lt;code&gt;ListHostedZones&lt;/code&gt;, &lt;code&gt;Marker&lt;/code&gt; is the value that you specified for the &lt;code&gt;marker&lt;/code&gt; parameter in the request that produced the current response. |  |
|**isTruncated** | **Boolean** | A flag indicating whether there are more hosted zones to be listed. If the response was truncated, you can get more hosted zones by submitting another &lt;code&gt;ListHostedZones&lt;/code&gt; request and specifying the value of &lt;code&gt;NextMarker&lt;/code&gt; in the &lt;code&gt;marker&lt;/code&gt; parameter. |  |
|**nextMarker** | **String** | &lt;p&gt;If &lt;code&gt;IsTruncated&lt;/code&gt; is &lt;code&gt;true&lt;/code&gt;, the value of &lt;code&gt;NextMarker&lt;/code&gt; identifies the first hosted zone in the next group of hosted zones. Submit another &lt;code&gt;ListHostedZones&lt;/code&gt; request, and specify the value of &lt;code&gt;NextMarker&lt;/code&gt; from the response in the &lt;code&gt;marker&lt;/code&gt; parameter.&lt;/p&gt; &lt;p&gt;This element is present only if &lt;code&gt;IsTruncated&lt;/code&gt; is &lt;code&gt;true&lt;/code&gt;.&lt;/p&gt; |  [optional] |
|**maxItems** | **String** | The value that you specified for the &lt;code&gt;maxitems&lt;/code&gt; parameter in the call to &lt;code&gt;ListHostedZones&lt;/code&gt; that produced the current response. |  |



