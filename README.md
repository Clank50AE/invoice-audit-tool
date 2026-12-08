# Invoice Audit Tool

Audit invoice billing, compare two months, or review long-term trends in a desktop app for Windows and Linux.

**[Download for Linux](https://github.com/Clank50AE/invoice-audit-tool/releases/latest/download/InvoiceAuditTool-Linux.zip)** · **[Download the latest Windows version](https://github.com/Clank50AE/invoice-audit-tool/releases/latest/download/InvoiceAuditTool-Windows.zip)** · **[Download page](https://clank50ae.github.io/invoice-audit-tool/)** · **[Release notes](https://github.com/Clank50AE/invoice-audit-tool/releases)**

## Get started

1. Download the ZIP for your operating system and extract it to a folder you can write to, such as Downloads.
2. On Linux, open `InvoiceAuditTool` (or run `./InvoiceAuditTool` in its folder). On Windows, open `InvoiceAuditTool.exe`. No Python installation is needed. If Linux does not allow execution after extracting, run `chmod +x InvoiceAuditTool` once.
3. Audit one report is selected by default. Choose your Excel invoice and where to save the PDF, then select Generate PDF.
4. The PDF and highlighted Excel review copy open automatically.

The app supports standard invoice exports and cover-page workbooks with an Invoice Report detail tab. It also offers two-month and long-term comparisons.

## Automatic updates

V11 and later check this repository's latest published release at startup. A newer version for your operating system is downloaded automatically, its SHA-256 checksum is verified, and the app replaces itself and restarts before you begin working. If the update service is unavailable, the existing version opens normally. Keep the app in a writable folder so it can update without administrator access.

V10 and earlier need this one-time manual installation of V11 to gain automatic updates. There is also a Check for updates button in the app.

## Invoice data and Samsara

Invoice files are processed locally. Update requests do not include invoices or Samsara keys. This public build contains **no bundled Samsara API key**. For driver-hours comparisons, enter your own key in the optional masked field; it is not saved. You can also supply it through the `SAMSARA_TOKEN` environment variable. Invoice audits do not need a key. A key is sent only to Samsara when you request driver-hours data.

## PDF review checkboxes

Each finding has a Reviewed checkbox. The overall indicator checks when all findings are checked and clears when one is unchecked. Open the PDF in Adobe Acrobat Reader with JavaScript enabled for the automatic indicator; browser viewers may not support it. Save the PDF to keep checkmarks.

## For release maintainers

Create a published release with a semantic version tag such as `v12.0.0` (not a draft or prerelease). Upload approved, key-free builds for both platforms using the exact asset names **InvoiceAuditTool-Windows.zip** and **InvoiceAuditTool-Linux.zip**. The Windows archive must contain `InvoiceAuditTool/InvoiceAuditTool.exe`; the Linux archive must contain `InvoiceAuditTool/InvoiceAuditTool`. GitHub supplies the SHA-256 asset digest used by the updater.

Never upload invoice spreadsheets, audit PDFs, API keys, credential modules, or older builds that contain bundled credentials. This repository hosts downloads and documentation; it does not contain customer invoices.
