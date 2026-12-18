# Intune Package Tool

Open index.html in a current Edge or Chrome browser, or serve this folder over HTTPS. No build, backend or installation is required. Keep the assets folder next to index.html.

Drop a single Windows installer or script into the box, then select Download. Clear cancels processing and discards the current package. The browser does not upload the input or run it.

## Scope

- One file per package. Use the Microsoft Win32 Content Prep Tool for folders, dependencies, catalogs, or automatic MSI metadata.
- Local Web Crypto processing uses several in-memory buffers. The single-file limit is 256 MiB. ZIP entries use the store method.
- This is an independent implementation of the ProfileVersion1 package format. The ToolVersion field is a compatibility value. No Microsoft executable is bundled. Test in your Intune environment before deployment.
- Keep the package private. Its metadata includes the decryption keys.
- If deploying with a Content Security Policy, allow local scripts and blob: workers.
- The footer links to https://github.com/JustinVerstijnen/IntunePackageTool. Update it if publishing elsewhere.

Based on Email Header Analyzer by Justin Verstijnen (see LICENSE).

## Command line

Select Command line to build and copy a Windows Command Prompt command for Microsoft IntuneWinAppUtil.exe. The source and output folders are examples. Replace them with actual local folders. Nothing is executed or embedded. Clear or importing a new file resets the examples.
