
Outlook provides during drag-and-drop in addition to mail or attachment content some short information in text format. DDAddin can replace this data by more detailed and more useful data, which can be processed by the receiving application.

# Outlook's Text Information 

The original text information supplied form Outlook contains of one line per dragged mail plus a header line. For each mail, sender name, subject, receive date and size is provided, separated by TAB characters. In the following example, three mails were dropped into a HTML TEXTAREA on a German Outlook and Windows:

[[/images/outlook-dd-text.png|Outlook Drag Drop Text Data]]

# DDaddin's Text Information as JSON Object

The option "Meta information" available in the Ribbon tab instructs DDAddin to replace the sparse text provided by Outlook by a JSON Object. The following example shows how the data looks like when dropped into a HTML TEXTAREA:

[[/images/ddaddin-dd-text.png|DDAddin Drag Drop Text Data]]