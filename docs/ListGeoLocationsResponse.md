

# ListGeoLocationsResponse

A complex type containing the response information for the request.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**geoLocationDetailsList** | [**List&lt;GeoLocationDetails&gt;**](GeoLocationDetails.md) | A complex type that contains one &lt;code&gt;GeoLocationDetails&lt;/code&gt; element for each location that Amazon Route 53 supports for geolocation. |  |
|**isTruncated** | **Boolean** | A value that indicates whether more locations remain to be listed after the last location in this response. If so, the value of &lt;code&gt;IsTruncated&lt;/code&gt; is &lt;code&gt;true&lt;/code&gt;. To get more values, submit another request and include the values of &lt;code&gt;NextContinentCode&lt;/code&gt;, &lt;code&gt;NextCountryCode&lt;/code&gt;, and &lt;code&gt;NextSubdivisionCode&lt;/code&gt; in the &lt;code&gt;startcontinentcode&lt;/code&gt;, &lt;code&gt;startcountrycode&lt;/code&gt;, and &lt;code&gt;startsubdivisioncode&lt;/code&gt;, as applicable. |  |
|**nextContinentCode** | **String** | If &lt;code&gt;IsTruncated&lt;/code&gt; is &lt;code&gt;true&lt;/code&gt;, you can make a follow-up request to display more locations. Enter the value of &lt;code&gt;NextContinentCode&lt;/code&gt; in the &lt;code&gt;startcontinentcode&lt;/code&gt; parameter in another &lt;code&gt;ListGeoLocations&lt;/code&gt; request. |  [optional] |
|**nextCountryCode** | **String** | If &lt;code&gt;IsTruncated&lt;/code&gt; is &lt;code&gt;true&lt;/code&gt;, you can make a follow-up request to display more locations. Enter the value of &lt;code&gt;NextCountryCode&lt;/code&gt; in the &lt;code&gt;startcountrycode&lt;/code&gt; parameter in another &lt;code&gt;ListGeoLocations&lt;/code&gt; request. |  [optional] |
|**nextSubdivisionCode** | **String** | If &lt;code&gt;IsTruncated&lt;/code&gt; is &lt;code&gt;true&lt;/code&gt;, you can make a follow-up request to display more locations. Enter the value of &lt;code&gt;NextSubdivisionCode&lt;/code&gt; in the &lt;code&gt;startsubdivisioncode&lt;/code&gt; parameter in another &lt;code&gt;ListGeoLocations&lt;/code&gt; request. |  [optional] |
|**maxItems** | **String** | The value that you specified for &lt;code&gt;MaxItems&lt;/code&gt; in the request. |  |



