

# CollectionSummary

A complex type that is an entry in an <a href=\"https://docs.aws.amazon.com/Route53/latest/APIReference/API_CidrCollection.html\">CidrCollection</a> array.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**arn** | **String** | The ARN of the collection summary. Can be used to reference the collection in IAM policy or cross-account. |  [optional] |
|**id** | **String** | Unique ID for the CIDR collection. |  [optional] |
|**name** | **String** | The name of a CIDR collection. |  [optional] |
|**version** | **Integer** | A sequential counter that Route 53 sets to 1 when you create a CIDR collection and increments by 1 each time you update settings for the CIDR collection. |  [optional] |



