This plug-in contains field which is rendered as button. When user clicks the button issue data copying to clipboard by some defined template.

**Features:**
* _Copy To Clipboard_ is custom field which is rendered as button. When user clicks the button issue data copying to clipboard by some defined template into custom field configuration.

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

* _Copy Pattern_ - the velocity template with variables:
1. $issue [Issue Java Object](https://docs.atlassian.com/jira/server/com/atlassian/jira/issue/Issue.html)
2. $customFieldManager [CustomFieldManager class](https://docs.atlassian.com/jira/server/com/atlassian/jira/issue/CustomFieldManager.html)
See, **Pic 3**.
<center><img src="copy_3.png"/></center>
<center>Pic 3</center>

**3.** Working with the fields.

On view screen a _Copy To Clipboard_ looks like in the following picture (see, **Pic 4**).
<center><img src="copy_4.png"/></center>
<center>Pic 4</center>

On a list view screen a _Copy To Clipboard_ looks like in the following picture (see, **Pic 5**).
<center><img src="copy_5.png"/></center>
<center>Pic 5</center>

**4.** Pattern examples:

* Base pattern for commit:
  ```
  $issue.key: $issue.summary
  ```

* Copy with custom field value:
  ```
  #set($field = $customFieldManager.getCustomFieldObject("customfield_10002"))
  #set($fieldval = $issue.getCustomFieldValue($field))
  $issue.key: $issue.summary (Field Value: $fieldval)
  ```
* Copy link
  ```
  $baseUrl/browse/$issue.key
  ```