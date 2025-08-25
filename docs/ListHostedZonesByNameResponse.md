

# ListHostedZonesByNameResponse

A complex type that contains the response information for the request.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**hostedZones** | [**List&lt;HostedZone&gt;**](HostedZone.md) | A complex type that contains general information about the hosted zone. |  |
|**dnSName** | **String** | For the second and subsequent calls to &lt;code&gt;ListHostedZonesByName&lt;/code&gt;, &lt;code&gt;DNSName&lt;/code&gt; is the value that you specified for the &lt;code&gt;dnsname&lt;/code&gt; parameter in the request that produced the current response. |  [optional] |
|**hostedZoneId** | **String** | The ID that Amazon Route 53 assigned to the hosted zone when you created it. |  [optional] |
|**isTruncated** | **Boolean** | A flag that indicates whether there are more hosted zones to be listed. If the response was truncated, you can get the next group of &lt;code&gt;maxitems&lt;/code&gt; hosted zones by calling &lt;code&gt;ListHostedZonesByName&lt;/code&gt; again and specifying the values of &lt;code&gt;NextDNSName&lt;/code&gt; and &lt;code&gt;NextHostedZoneId&lt;/code&gt; elements in the &lt;code&gt;dnsname&lt;/code&gt; and &lt;code&gt;hostedzoneid&lt;/code&gt; parameters. |  |
|**nextDNSName** | **String** | &lt;p&gt;If &lt;code&gt;IsTruncated&lt;/code&gt; is true, the value of &lt;code&gt;NextDNSName&lt;/code&gt; is the name of the first hosted zone in the next group of &lt;code&gt;maxitems&lt;/code&gt; hosted zones. Call &lt;code&gt;ListHostedZonesByName&lt;/code&gt; again and specify the value of &lt;code&gt;NextDNSName&lt;/code&gt; and &lt;code&gt;NextHostedZoneId&lt;/code&gt; in the &lt;code&gt;dnsname&lt;/code&gt; and &lt;code&gt;hostedzoneid&lt;/code&gt; parameters, respectively.&lt;/p&gt; &lt;p&gt;This element is present only if &lt;code&gt;IsTruncated&lt;/code&gt; is &lt;code&gt;true&lt;/code&gt;.&lt;/p&gt; |  [optional] |
|**nextHostedZoneId** | **String** | &lt;p&gt;If &lt;code&gt;IsTruncated&lt;/code&gt; is &lt;code&gt;true&lt;/code&gt;, the value of &lt;code&gt;NextHostedZoneId&lt;/code&gt; identifies the first hosted zone in the next group of &lt;code&gt;maxitems&lt;/code&gt; hosted zones. Call &lt;code&gt;ListHostedZonesByName&lt;/code&gt; again and specify the value of &lt;code&gt;NextDNSName&lt;/code&gt; and &lt;code&gt;NextHostedZoneId&lt;/code&gt; in the &lt;code&gt;dnsname&lt;/code&gt; and &lt;code&gt;hostedzoneid&lt;/code&gt; parameters, respectively.&lt;/p&gt; &lt;p&gt;This element is present only if &lt;code&gt;IsTruncated&lt;/code&gt; is &lt;code&gt;true&lt;/code&gt;.&lt;/p&gt; |  [optional] |
|**maxItems** | **String** | The value that you specified for the &lt;code&gt;maxitems&lt;/code&gt; parameter in the call to &lt;code&gt;ListHostedZonesByName&lt;/code&gt; that produced the current response. |  |



