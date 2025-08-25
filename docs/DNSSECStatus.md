

# DNSSECStatus

A string repesenting the status of DNSSEC signing.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**serveSignature** | **String** | &lt;p&gt;A string that represents the current hosted zone signing status.&lt;/p&gt; &lt;p&gt;Status can have one of the following values:&lt;/p&gt; &lt;dl&gt; &lt;dt&gt;SIGNING&lt;/dt&gt; &lt;dd&gt; &lt;p&gt;DNSSEC signing is enabled for the hosted zone.&lt;/p&gt; &lt;/dd&gt; &lt;dt&gt;NOT_SIGNING&lt;/dt&gt; &lt;dd&gt; &lt;p&gt;DNSSEC signing is not enabled for the hosted zone.&lt;/p&gt; &lt;/dd&gt; &lt;dt&gt;DELETING&lt;/dt&gt; &lt;dd&gt; &lt;p&gt;DNSSEC signing is in the process of being removed for the hosted zone.&lt;/p&gt; &lt;/dd&gt; &lt;dt&gt;ACTION_NEEDED&lt;/dt&gt; &lt;dd&gt; &lt;p&gt;There is a problem with signing in the hosted zone that requires you to take action to resolve. For example, the customer managed key might have been deleted, or the permissions for the customer managed key might have been changed.&lt;/p&gt; &lt;/dd&gt; &lt;dt&gt;INTERNAL_FAILURE&lt;/dt&gt; &lt;dd&gt; &lt;p&gt;There was an error during a request. Before you can continue to work with DNSSEC signing, including with key-signing keys (KSKs), you must correct the problem by enabling or disabling DNSSEC signing for the hosted zone.&lt;/p&gt; &lt;/dd&gt; &lt;/dl&gt; |  [optional] |
|**statusMessage** | **String** | The status message provided for the following DNSSEC signing status: &lt;code&gt;INTERNAL_FAILURE&lt;/code&gt;. The status message includes information about what the problem might be and steps that you can take to correct the issue. |  [optional] |



