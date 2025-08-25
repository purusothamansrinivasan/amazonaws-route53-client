

# TestDNSAnswerResponse

A complex type that contains the response to a <code>TestDNSAnswer</code> request. 

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**nameserver** | **String** | The Amazon Route 53 name server used to respond to the request. |  |
|**recordName** | **String** | The name of the resource record set that you submitted a request for. |  |
|**recordType** | **RRType** | The type of the resource record set that you submitted a request for. |  |
|**recordData** | **List&lt;String&gt;** | A list that contains values that Amazon Route 53 returned for this resource record set. |  |
|**responseCode** | **String** | A code that indicates whether the request is valid or not. The most common response code is &lt;code&gt;NOERROR&lt;/code&gt;, meaning that the request is valid. If the response is not valid, Amazon Route 53 returns a response code that describes the error. For a list of possible response codes, see &lt;a href&#x3D;\&quot;http://www.iana.org/assignments/dns-parameters/dns-parameters.xhtml#dns-parameters-6\&quot;&gt;DNS RCODES&lt;/a&gt; on the IANA website.  |  |
|**protocol** | **String** | The protocol that Amazon Route 53 used to respond to the request, either &lt;code&gt;UDP&lt;/code&gt; or &lt;code&gt;TCP&lt;/code&gt;.  |  |



