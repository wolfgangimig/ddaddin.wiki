Outlook Drag&Drop could also be handled by a Browser plugin, like the one of [Fabasoft](https://www.fabasoft.com/en). In this case, DDAddin could disturb the plugin's functionality, because it does not recognize anymore that the dropped data is created in Outlook. To workaround this circumstance, DDAddin can be disabled by a button on Outlook's ribbon bar.


![Outlook Ribbon Button](https://raw.githubusercontent.com/wolfgangimig/ddaddin/master/ddaddin-ribbon.png)


In order to install this button, enter a list of values in the field "Optional Button to Enable..." of the installation dialog in the following format:

    <ribbon tab name>;<ribbon group name>;<button-caption-active>,<button-caption-inactive>

The following example creates a ribbon button as shown in the screenshot above:

    DDAddin;Drag/Drop;Active,Inactive

![Outlook Ribbon Button](https://raw.githubusercontent.com/wolfgangimig/ddaddin/master/inst-ribbon.png)


The button definition can be passed as a property value for `DDADDIN_RIBBONINFO` to MSIEXEC in a silent installation:

    msiexec /i ddaddin64.msi  /l* inst.log DDADDIN_LICENSE="Your License Key" DDADDIN_RIBBONINFO="DDAddin;Drag/Drop;Active,Inactive"



