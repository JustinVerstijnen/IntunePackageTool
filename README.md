# Intune Package Tool

Open index.html in a current Edge or Chrome browser, or serve this folder over HTTPS. No build, backend or installation is required. Keep the assets folder next to index.html.

Click the box to select one Windows installer or script, or drop it there, then select Download. Clear cancels processing and discards the current package. The browser does not upload the input or run it.

## Scope

- One file per package. Use the Microsoft Win32 Content Prep Tool for folders, dependencies, catalogs, or automatic MSI metadata.
- Local Web Crypto processing uses several in-memory buffers. The single-file limit is 256 MiB. ZIP entries use the store method.
- This is an independent implementation of the ProfileVersion1 package format. The ToolVersion field is a compatibility value. No Microsoft executable is bundled. Test in your Intune environment before deployment.
- Keep the package private. Its metadata includes the decryption keys.
- If deploying with a Content Security Policy, allow local scripts and blob: workers.
- The footer links to https://github.com/JustinVerstijnen/IntunePackageTool. Update it if publishing elsewhere.

Based on Email Header Analyzer by Justin Verstijnen (see LICENSE).

## External services

The page loads Umami Cloud and Google AdSense using the same website ID, publisher ID and ad slot as Email Header Analyzer. The packager works locally without these services. No file names or file contents are passed to analytics by the packaging code.
