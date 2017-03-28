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

