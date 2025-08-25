

# Tag

A complex type that contains information about a tag that you want to add or edit for the specified health check or hosted zone.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**key** | **String** | &lt;p&gt;The value of &lt;code&gt;Key&lt;/code&gt; depends on the operation that you want to perform:&lt;/p&gt; &lt;ul&gt; &lt;li&gt; &lt;p&gt; &lt;b&gt;Add a tag to a health check or hosted zone&lt;/b&gt;: &lt;code&gt;Key&lt;/code&gt; is the name that you want to give the new tag.&lt;/p&gt; &lt;/li&gt; &lt;li&gt; &lt;p&gt; &lt;b&gt;Edit a tag&lt;/b&gt;: &lt;code&gt;Key&lt;/code&gt; is the name of the tag that you want to change the &lt;code&gt;Value&lt;/code&gt; for.&lt;/p&gt; &lt;/li&gt; &lt;li&gt; &lt;p&gt; &lt;b&gt; Delete a key&lt;/b&gt;: &lt;code&gt;Key&lt;/code&gt; is the name of the tag you want to remove.&lt;/p&gt; &lt;/li&gt; &lt;li&gt; &lt;p&gt; &lt;b&gt;Give a name to a health check&lt;/b&gt;: Edit the default &lt;code&gt;Name&lt;/code&gt; tag. In the Amazon Route 53 console, the list of your health checks includes a &lt;b&gt;Name&lt;/b&gt; column that lets you see the name that you&#39;ve given to each health check.&lt;/p&gt; &lt;/li&gt; &lt;/ul&gt; |  [optional] |
|**value** | **String** | &lt;p&gt;The value of &lt;code&gt;Value&lt;/code&gt; depends on the operation that you want to perform:&lt;/p&gt; &lt;ul&gt; &lt;li&gt; &lt;p&gt; &lt;b&gt;Add a tag to a health check or hosted zone&lt;/b&gt;: &lt;code&gt;Value&lt;/code&gt; is the value that you want to give the new tag.&lt;/p&gt; &lt;/li&gt; &lt;li&gt; &lt;p&gt; &lt;b&gt;Edit a tag&lt;/b&gt;: &lt;code&gt;Value&lt;/code&gt; is the new value that you want to assign the tag.&lt;/p&gt; &lt;/li&gt; &lt;/ul&gt; |  [optional] |



