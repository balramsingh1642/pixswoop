# Privacy Policy for PixSwoop

**Last Updated:** December 18, 2026  
**Developer:** Balram Singh

## Overview
PixSwoop is a 100% offline Optical Character Recognition (OCR) Chrome extension. Your privacy is fundamental to how PixSwoop is built: **all image capture, text recognition, and clipboard operations happen entirely on your local device.**

## Data Collection
PixSwoop **does not collect, store, transmit, sell, or share** any personal data, browsing history, webpage content, screenshots, or extracted text.

* **No external servers:** Captured screen regions and extracted text never leave your browser.
* **No analytics or tracking:** PixSwoop does not use cookies, telemetry, crash reporters, or third-party tracking scripts.
* **No account required:** You do not need to sign in or provide any personal information to use the extension.

## How Permissions Are Used
PixSwoop requests only the browser permissions strictly required to perform offline OCR:

* **Active Tab & Scripting:** Used only when you click the PixSwoop icon or trigger its shortcut to display the region-selection overlay and capture the selected area of the visible tab.
* **Offscreen Document:** Used locally to crop captured regions and run the offline WebAssembly (WASM) OCR engine.
* **Clipboard Write:** Used solely to copy the extracted text to your system clipboard when OCR completes.
* **Storage:** Used strictly to save your local extension preferences (such as OCR language and UI settings) inside your browser via `chrome.storage`.
* **Alarms:** Used for local background maintenance, such as closing idle offscreen documents to free memory.

## Third-Party Services
PixSwoop does not integrate with any third-party APIs, advertising networks, or external services.

## Children's Privacy
Because PixSwoop does not collect any user data, it does not knowingly collect personal information from anyone, including children under 13.

## Changes to This Policy
If PixSwoop's data practices ever change in a future update, this Privacy Policy will be updated here along with the "Last Updated" date before those changes take effect.

## Contact
If you have questions about this Privacy Policy or how PixSwoop works, please contact:

* **Developer:** Balram Singh  
* **Email:** balramsingh1642@gmail.com
