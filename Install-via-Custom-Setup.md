### Incorporate Merge Module
In order to create your own setup, you can integrate the merge modules found in [CustomSetups.zip](http://www.wilutions.com/files/CustomSetups.zip) with your setup.

### Installation Parameters from "install.cfg"
The installation parameters (license, Addin name, ...) have to be obtained in a text file named "install.cfg" in the installation directory. It should be encoded in UTF-8 and start with a Byte Order Mark (Use "Save-As..." in Notepad). The file consists of one key-value pair per line. Key and value are separated by an equal sign. The following lines show an example:

    License=DEMO
    AddinFriendlyName=My Addin
    AddinDescription=My Description
    KeepTempFilesMinutes=1440
    MaxFiles=-1

Whereby:
* "DEMO" is the license key (mandatory)
* "My Addin" is the name of the Addin (optional, default: "DnD to HTML5 Addin for Microsoft Outlook")
* "My Description" is the description of the Addin (optional, Addin name is used as default)
* KeepTempFilesMinutes and MaxFiles are described [here](https://github.com/wolfgangimig/ddaddin/wiki/Configuration-Options) (optional).

### Visual Studio Setup Projects
Setup project templates can be found in [CustomSetups.zip](http://www.wilutions.com/files/CustomSetups.zip). They are created with [Microsoft Visual Studio 2013 Installer Projects](https://visualstudiogallery.msdn.microsoft.com/9abe329c-9bba-44a1-be59-0fbf6151054d).


### Other Options
[Install via DLL-Function-Call](https://github.com/wolfgangimig/ddaddin/wiki/Install-via-DLL-Function-Call)

[Install via RUNDLL32.EXE](https://github.com/wolfgangimig/ddaddin/wiki/Install-via-RUNDLL32.EXE)