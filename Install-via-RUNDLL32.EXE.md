### Install DDAddin via RUNDLL32.EXE

[RUNDLL32.EXE](https://support.microsoft.com/en-us/kb/164787) is a command line utility program provided by Windows. This program takes a DLL file, a function name from this DLL, and a command line string as arguments. It loads the DLL and invokes the function passing the command string. RUNDLL32.EXE can be used to install DDAddin by invoking the following shell command:

    RUNDLL32.EXE ddaddin64.dll,RunInstall "DEMO\My Addin\My Description"

Whereby:
* "DEMO" is the license key (mandatory)
* "My Addin" is the name of the Addin (optional, default: "DnD to HTML5 Addin for Microsoft Outlook")
* "My Description" is the description of the Addin (optional, Addin name is used as default)

In order to uninstall execute:

    RUNDLL32.EXE ddaddin64.dll,RunUninstall 


_Hint: ddaddin64.dll can be found in_ [CustomSetups.zip](http://www.wilutions.com/files/CustomSetups.zip).

