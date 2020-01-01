Several registry values are read by DDAddin.

### General

The configuration options can be set under HKEY_LOCAL_MACHINE\SOFTWARE or HKEY_CURRENT_USER\SOFTWARE. For machine related options and Outlook 32bit, the keys have to be created under HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node.

In the following, the keys are described under root key HKEY_LOCAL_MACHINE\SOFTWARE in Windows Registry file format. 


### License
The license key is stored as the default value of the following key:

    [HKEY_LOCAL_MACHINE\SOFTWARE\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\License]
    @="your license"

### Maximum Files to Drag
This value defines, how many items can be dragged.

    [HKEY_LOCAL_MACHINE\SOFTWARE\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook]
    "MaxFiles"="-1"

Values:

    "1" : Only one item can be dragged (default before 1.0.5).
    "-1": no limit (default since 1.0.5).
    "0" : DDAddin does not transform drag-and-drop data.
    "<n>": n > 0, number of items that can be dragged.

### KeepTempFilesMinutes
The temporary files that are created for the dragged Outlook items are kept available for this number of minutes. The default value is 1440 minutes, which is the same as one day.

    [HKEY_LOCAL_MACHINE\SOFTWARE\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook]
    "KeepTempFilesMinutes"="1440"

### Logging
When looking for problems, a log file can be written that reports helpful program execution and state information.

    [HKEY_CURRENT_USER\Software\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook]
    "LogLevel"="debug"
    "LogAppend"="false"
    "LogFile"="d:\\temp\\log\\ddaddin.log"


### Target Effect
If Outlook item (e.g. mail) is dragged into another application, ignore the drop effect (COPY or MOVE) 
returned from this application.
Default value is true: Outlook receives always the COPY effect which keeps the item 
where it is and does not move it to the folder of deleted items.
The key is set for the current user if she or he clicks the check-box "Always copy" on the [[ribbon tab|Ribbon-Tab]].

    [HKEY_LOCAL_MACHINE\Software\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\
    IgnoreTargetEffectIfDroppedIntoOtherApplication]
    @="true"

### Ribbon Tab Title
If the following key is set, a  [[ribbon tab|Ribbon-Tab]] is added to Outlooks user interface which allows to control DDAddin's behavior. The registry key defines the title of the tab. Or, if "true" (without quotes) is given, the tab is shown with it's default title.

	[HKEY_LOCAL_MACHINE\SOFTWARE\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\Ribbon.Microsoft.Outlook.Explorer]
	@="2;ribbon tab title or true

### Enable/Disable DDAddin
In order to enable or disable DDAddin, set the this registry key as "true" or "false, default is "false" (enabled). The key is set for the current user if she or he clicks the related button on the  [[ribbon tab|Ribbon-Tab]].

	[HKEY_LOCAL_MACHINE\Software\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\Locked]
	@="false"

or

	[HKEY_CURRENT_USER\Software\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\Locked]
	@="false"

### Provide Mail Information as JSON Object
Some useful information about the mails being dragged can be provided in the text field of the drag-and-drop data in JSON format. See [Drag & Drop JSON format](Drag-Drop-Text-Data).
To activate this format, see section "Text Format".

### Text Format
By default, Outlook sets the text field of the drag-and-drop data as a plain text table with receive date, subject and sender. DDAddin can create some more detailled information in JSON format. Furthermore, providing text information can be disabled at all, e.g. to support SAP GUI. Either set the following registry key or select the format in DDAddin's [[ribbon tab|Ribbon-Tab]].
Allowed values for this option are "table" (Outlook table format), "json" (DDAddin JSON format), "none" (no text information, default). 

	[HKEY_LOCAL_MACHINE\Software\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\TextFormat]
	@="none"

or

	[HKEY_CURRENT_USER\Software\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\TextFormat]
	@="none"


### Mail Format MSG/EML
Mail items can be converted to EML when dropped in another application. Allowed values are "eml" and "msg", default is MSG format (no conversion). The key is set for the current user if she or he selects a format in the combo-box "Format" on the  [[ribbon tab|Ribbon-Tab]]. 

	[HKEY_LOCAL_MACHINE\Software\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\Format]
	@="eml"

or

	[HKEY_CURRENT_USER\Software\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\Format]
	@="eml"


### Save mails when user starts to drag
DDAddin versions before 2.0 copied the mail items to the temporary folder when the drag operation starts. If many files are selected, the mouse cursor could show the drag cursor with delay. In version 2.0, the mails are copied when they are dropped outside Outlook. When the user starts to drag, only dummy files are created with empty content. To be prepared for target applications that require to have the contents during the drag operation, this option lets DDAddin to behave like version 1.x.

	[HKEY_LOCAL_MACHINE\Software\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\SaveOnBeginDrag]
	@="true"

or

	[HKEY_CURRENT_USER\Software\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\SaveOnBeginDrag]
	@="true"


### Handle copy/paste from clipboard 
Since version 2.0.8.
To allow mail or attachment items to be copied via clipboard into a browser, set this value as "true". Default is "false".

	[HKEY_LOCAL_MACHINE\Software\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\CaptureClipboard]
	@="true"

or

	[HKEY_CURRENT_USER\Software\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\CaptureClipboard]
	@="true"


### Decrypt mail 
Since version 2.3.0.
Decrypt and un-sign encrypted mails during DnD. This option uses Outlook API functions that are not available in Outlook's user interface. As several tests show, this functions only work for HTML encoded mails saved in MSG format.	HTML encoded mails saved as EML, or RTF encoded mails lead to an empty body.

HKEY_CURRENT_USER\Software\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\DecryptEnabled

			In a particular customer environment, even HTML encoded mails saved as MSG lost their body for unknown reasons.
			In this environment, the Redemption library, http://www.dimastr.com/redemption/home.htm, allows to decrypt mails.
			Registry option DecryptWithRedemption="true" enables Redmption libraray for decryption.

HKEY_CURRENT_USER\Software\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\DecryptEnabled