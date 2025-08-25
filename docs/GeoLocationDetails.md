

# GeoLocationDetails

A complex type that contains the codes and full continent, country, and subdivision names for the specified <code>geolocation</code> code.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**continentCode** | **String** | The two-letter code for the continent. |  [optional] |
|**continentName** | **String** | The full name of the continent. |  [optional] |
|**countryCode** | **String** | The two-letter code for the country. |  [optional] |
|**countryName** | **String** | The name of the country. |  [optional] |
|**subdivisionCode** | **String** | The code for the subdivision, such as a particular state within the United States. For a list of US state abbreviations, see &lt;a href&#x3D;\&quot;https://pe.usps.com/text/pub28/28apb.htm\&quot;&gt;Appendix B: Two–Letter State and Possession Abbreviations&lt;/a&gt; on the United States Postal Service website. For a list of all supported subdivision codes, use the &lt;a href&#x3D;\&quot;https://docs.aws.amazon.com/Route53/latest/APIReference/API_ListGeoLocations.html\&quot;&gt;ListGeoLocations&lt;/a&gt; API. |  [optional] |
|**subdivisionName** | **String** | The full name of the subdivision. Route 53 currently supports only states in the United States. |  [optional] |



