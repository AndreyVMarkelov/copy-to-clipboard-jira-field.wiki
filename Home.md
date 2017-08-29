This plugin contains fields which obtain values from HTTP request in XML or JSON formats. Searchers are available for all custom fields.

**Features:**
* _JSON Request Custom Field_ - is the select field which obtains values from JSON response via JSONPath (http://goessner.net/articles/JsonPath/). If default value is set then this value will be added to list values;
* _XML Request Custom Field_ - is the select field which obtains values from XML response via XPath. If default value is set then this value will be added to list values;
* _JSON Multi Request Custom Field_ - is the multi select field which obtains values from JSON response via JSONPath (http://goessner.net/articles/JsonPath/). If default value is set then this value will be added to list values;
* _XML Multi Request Custom Field_ - is the multi select field which obtains values from XML response via XPath. If default value is set then this value will be added to list values.

**Installation and upgrade:**

Open JIRA's plugin manager, and in the _Find new add-ons_ section search for _HTTP Feed Custom Fields_ and click _Install_.
Alternatively, you can start from the Atlassian Marketplace page of [HTTP Feed Custom Fields](https://marketplace.atlassian.com/plugins/ru.andreymarkelov.atlas.plugins.requestedfields).

**Steps to configure:**

I will configure only _XML Request Custom Field_ because configuring other fields is similar.

**1.** Create new _XML Request Custom Field_.

For JIRA versions before 6.1 in _Administration_, select _Custom Fields_ and click _Add Custom Field_. Select _XML Request Custom Field_ (see, **Pic 1**) and click _Next_.
<center><img src="v11.png"/></center>
<center>Pic 1</center>

For JIRA versions after 6.1 in _Administration_ in section _Issues_, select _Custom Fields_ and click _Add Custom Field_. Select _XML Request Custom Field_ (see, **Pic 2**) and click _Next_.
<center><img src="v99.png"/></center>
<center>Pic 2</center>

On details page, provide list name and description. Also, please, make sure that searcher is set. Defaults are Any issue type and Global context (see, **Pic 3**). Click _Finish_.
<center><img src="v22.png"/></center>
<center>Pic 3</center>

On the next screen, associate list with one or all screens. Click _Update_.

**2.** Configure value provider and default value.

On the Custom Fields page, scroll down to your new custom field. On the right, click the drop-down and select _Configure_ (see, **Pic 4**).
<center><img src="v33.png"/></center>
<center>Pic 4</center>

On the opened screen, click find and click _Edit XML|JSON Http Settings_ (see, **Pic 5**).
<center><img src="v44.png"/></center>
<center>Pic 5</center>

On the next screen, specify field settings. The settings are:

* _URL_ - the URL to required resource. For GET request may contain GET parameters;
* _Basic Auth Username_ - username for basic access authentication if required;
* _Basic Auth Password_ - password for basic access authentication if required;
* _Request Type_ - HTTP request type (GET, POST);
* _Request Data_ - body of HTTP Post request;
* _XPath_ or _JSON Path_ - path for getting values.

When required fields are configured, click _Done_ (see, **Pic 6**).
<center><img src="v55.png"/></center>
<center>Pic 6</center>

Now again on _Configure Custom Field_ page you can specify default value for the field, just click to _Edit Default Value_ (see, **Pic 7**).
<center><img src="v66.png"/></center>
<center>Pic 7</center>

**3.** Working with the fields.

On create and edit screens a _XML Request Custom Field_ looks like in the following picture (see, **Pic 8**).
<center><img src="v77.png"/></center>
<center>Pic 8</center>

On a view screen a _XML Request Custom Field_ looks like in the following picture (see, **Pic 9**).
<center><img src="v88.png"/></center>
<center>Pic 9</center>

**4.** Sample of settings for testing

URL - [http://maps.googleapis.com/maps/api/geocode/xml?address=1600+Amphitheatre+Parkway,+Mountain+View,+CA&sensor=true](http://maps.googleapis.com/maps/api/geocode/xml?address=1600+Amphitheatre+Parkway,+Mountain+View,+CA&sensor=true);

Request Type - GET;

XPath - //GeocodeResponse/result/address_component/long_name/text().

