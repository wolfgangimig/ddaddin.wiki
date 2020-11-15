# Installation of PER-INSTALLATION (formerly NAMED USER) fails on Windows 7

If the installation fails with message "The license key could not be verified..." install the Windows update for TLS 1.1/1.2 as described [here](https://support.microsoft.com/en-us/help/3140245/update-to-enable-tls-1-1-and-tls-1-2-as-default-secure-protocols-in-wi).
Follow the "Update detail information" section on this page to set the "DefaultSecureProtocols" registry entries. You may want to use the "Easy fix" method to add the required subkeys automatically.

# Mails deleted from Outlook on DnD

A mail dragged onto a website should not be deleted from Outlook (or moved to trash) by default. However, this seems to happen in some environments or for some websites. If you have access to the source code of the website, the following statements can help to solve the problem.

    onDrop(event: any) {
        // Ensure to use the copy dropEffect. On some browser this is default to none.
        event.dataTransfer.dropEffect = 'copy';
        event.stopPropagation();
        event.preventDefault();
       ...
    }
    onDragOver(event: any) {
        // Ensure to use the copy dropEffect. On some browser this is default to none.
        event.dataTransfer.dropEffect = 'copy';
        event.stopPropagation();
        event.preventDefault();
    }


