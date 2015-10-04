DDAddin can be installed via a function call provided by its DLL file. The following C++ code snipped shows how to achieve this:

    HMODULE hDDAddin = ::LoadLibrary(L"ddaddin64.dll");

    typedef UINT(__stdcall *INSTALL_FUNCTION)(LPCWSTR opts);
    INSTALL_FUNCTION Install = (INSTALL_FUNCTION)::GetProcAddress(hDDAddin, "InstallAddin");

    Install("DEMO\\My Addin\\My Description");

Whereby:
* "DEMO" is the license key (mandatory)
* "My Addin" is the name of the Addin (optional, default: "DnD to HTML5 Addin for Microsoft Outlook")
* "My Description" is the description of the Addin (optional, Addin name is used as default)

In order to uninstall execute:

    INSTALL_FUNCTION Uninstall = (INSTALL_FUNCTION)::GetProcAddress(hDDAddin, "UninstallAddin");
    Uninstall(L"");


_Hint: ddaddin64.dll can be found in_ [CustomSetups.zip](http://www.wilutions.com/files/CustomSetups.zip).

