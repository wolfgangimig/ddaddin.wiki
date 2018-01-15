## MSI packages
Two MSI packages are provided to install DDAddin on Windows 32bit and Windows 64bit. You receive them as download links in your order fulfillment email.

* ddaddin64.msi: This package installs the Add-in for Windows 64bit and Outlook 32bit or Outlook 64bit.
* ddaddin32.msi: This package installs the Add-in for Windows 32bit and Outlook 32bit.

This packages can be easily deployed by Windows GPO. Use them as follows:
* If all target OS are **Windows 64bit**, then install **ddaddin64.msi**.
* If all target computers run **Outlook 32bit**, then install **ddaddin32.msi**.
* Otherwise, your GPO configuration has to distinguish between Windows 32bit/64bit and install the related package : ddaddin64.msi on Windows 64bit, ddaddin32.msi on Windows 32bit. 

### Deploy License Key as Registry Key
The license key is read from the Windows Registry. Deploy the following keys through Windows GPO 

    [HKEY_LOCAL_MACHINE\SOFTWARE\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\License]
    @="your license"
    [HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\License]
    @="your license"

_Hint: @="your license" means that you set the default value of the key [HKEY_LOCAL...] to "your license"._

### Pass License key as parameter to MSIEXEC
The license key can be passed as parameter DDADDIN_LICNENSE. 
E.g. an installation without showing a user interface can be achieved by this command:

    msiexec /i ddaddin64.msi /qn /l* inst.log DDADDIN_LICENSE="...Your License Key ..."

### Registry Keys to Install
As a reference, the following links list the registry keys set during installation to register the Add-in.
* [32bit Registry Keys](https://github.com/wolfgangimig/ddaddin/blob/master/ddaddin32.reg.txt)
* [64bit Registry Keys](https://github.com/wolfgangimig/ddaddin/blob/master/ddaddin64.reg.txt)
