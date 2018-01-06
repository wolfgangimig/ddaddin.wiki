DDAddin's functionality can be controlled on an optional Outlook Ribbon tab. 

[[/images/ribbon.png|Outlook Ribbon Tab]]

# Installation

To make this bar visible, enter a tab title in the setup:

[[/images/setup-ribbon.png|Outlook Ribbon Tab Installation]]

or set the title in the registry as described [[here|Configuration-Options#ribbon-tab-title]].

In addition to an explicit tab title, the word "true" (without quotes) shows the bar with a default title.

# Description

## Drag & Drop, Button Active/Inactive

This check-button enables or disables DDAddin. If disabled, DDAddin does not handle a drag-and-drop operation.

## Options

### Format MSG/EML

Select format EML, if mails should be converted into EML format when dropped into another application. Changes to the option are saved in the registry as described [[here|Configuration-Options#mail-format-msgeml]].

### Always copy

Basically, a drag-and-drop can copy or move an item. By holding down the SHIFT or CTRL key, the user can tell Windows which behavior she or he intends. But at least, the receiving application determines, which operation is performed. In case of a "move", the mail is deleted in Outlook, which is often not expected. Check "Always copy" in order to prevent the mail to be deleted.
Changes to the option are saved in the registry as described [[here|Configuration-Options#target-effect]].

### Meta information

The data being exchanged during a drag-and-drop operation can include several types of information. E.g. Outlook supplies in addition to the content of a mail item, a text field that contains the message subject, sender name and receive date separated by TAB characters.
The option "Meta information" replaces this short information by a JSON object that provides more detailed data about the mail. Web application can make use of this data e.g. to insert the mail into a list of items sorted by date.
Changes to the option are saved in the registry as described [[here|Configuration-Options#provide-mail-information-as-json-object]].


 


