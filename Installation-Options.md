You have the following options to automate deployment of DDAddin.

### Deploy Registry Key via Windows GPO
The license key is read from the Windows Registry. Deploy the following keys through Windows Group Policy 

    [HKEY_LOCAL_MACHINE\SOFTWARE\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\License]
    @="your license"
    [HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\License]
    @="your license"


### Silent installation by MSIEXEC
An installation without showing a user interface can be achieved by this command:

    msiexec /i ddaddin64.msi /qn /l* inst.log DDADDIN_LICENSE="...Your License Key ..."

### Incorporate Merge Module
In order to create your own setup, you can integrate the merge modules found in [CustomSetups.zip](http://www.wilutions.com/files/CustomSetups.zip) with your setup.

### Visual Studio Setup Projects
Setup project templates can be found in [CustomSetups.zip](http://www.wilutions.com/files/CustomSetups.zip). They are created with [Microsoft Visual Studio 2015 Installer Projects](https://visualstudiogallery.msdn.microsoft.com/f1cc3f3e-c300-40a7-8797-c509fb8933b9).


### Other Options
[Install via DLL-Function-Call](https://github.com/wolfgangimig/ddaddin/wiki/Install-via-DLL-Function-Call)

[Install via RUNDLL32.EXE](https://github.com/wolfgangimig/ddaddin/wiki/Install-via-RUNDLL32.EXE)