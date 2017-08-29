This plug-in contains field which renders as button clicking on which issue data copying to clipboard by some defined template.

**Features:**
* _Copy To Clipboard_ is field which renders as button clicking on which issue data copying to clipboard by some defined template into custom field configuration.

**Installation and upgrade:**

Open JIRA's plug-in manager, and in the _Find new add-ons_ section search for _Copy To Clipboard_ and click _Install_.
Alternatively, you can start from the Atlassian Marketplace page of [Copy To Clipboard](https://marketplace.atlassian.com/plugins/ru.andreymarkelov.atlas.plugins.copy-to-clipboard).

**Steps to configure:**

**1.** Create new _Copy To Clipboard_.

In _Administration_ in section _Issues_, select _Custom Fields_ and click _Add Custom Field_. Select _Copy To Clipboard_ (see, **Pic 1**) and click _Next_.
<center><img src="copy_1.png"/></center>
<center>Pic 1</center>

On details page, provide list name and description. Also, please, make sure that searcher is set. Defaults are Any issue type and Global context. Click _Finish_.

On the next screen, associate list with one or all screens. Click _Update_.

**2.** Configure template.

On the Custom Fields page, scroll down to your new custom field. On the right, click the drop-down and select _Configure_.

On the opened screen, click find and click _Edit Copy Pattern_ (see, **Pic 2**).
<center><img src="copy_2.png"/></center>
<center>Pic 2</center>

On the next screen, specify field settings. The settings are:

* _Copy Pattern_ - the velocity template with variable $issue (Issue Java Object)pattern URL to required resource. For GET request may contain GET parameters;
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

