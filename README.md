# Cardamom Tally Bridge - downloads

Windows installer downloads only. No source code lives here.

The Bridge reads Tally Prime on the office PC and syncs it to Cardamom.
It is **read-only**: it never writes a voucher, and never changes anything
in your books.

## Download

Go to [Releases](../../releases/latest) and download
`CardamomTallyBridge-Setup-<version>.exe`.

## Install

1. Run the .exe. No administrator rights are needed.
2. On first run, paste the access token when the app asks for it.
3. Open Tally Prime and load your companies.

The Bridge sits in the system tray and syncs by itself the moment Tally
opens. Nothing in this download contains an access token or any business
data - the token is entered by you, on your own machine, on first run.

## Requirements

- Windows 10 or later, 64-bit
- Tally Prime on the same PC, with XML/ODBC enabled on port 9000
