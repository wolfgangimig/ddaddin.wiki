DDAddin can be installed by a function call provided by its DLL file. The following C++ code snipped shows how to achieve this:

    HMODULE hDDAddin = ::LoadLibrary(L"ddaddin64.dll");

    typedef UINT(__stdcall *INSTALL_FUNCTION)(LPCWSTR opts);
    INSTALL_FUNCTION Install = (INSTALL_FUNCTION)::GetProcAddress(hDDAddin, "InstallAddin");
    INSTALL_FUNCTION Uninstall = (INSTALL_FUNCTION)::GetProcAddress(hDDAddin, "UninstallAddin");

    Install(opts.c_str());
