NEXUS DRIVE website + Windows download package

Upload the CONTENTS of this folder to your static host (for example, Netlify Drop).
Keep the downloads/ folder in the same deployed root as index.html.

Pages:
- index.html
- privacy.html
- terms.html

Windows download:
- downloads/NEXUS-DRIVE-Windows.zip
- Contains the uploaded payload package. Extract it before running nexus-drive-desktop.exe.
- Keep nexus-cli.exe and WebView2Loader.dll alongside the desktop executable.

BEFORE PUBLISHING:
1. Replace REPLACE_WITH_SUPPORT_EMAIL in index.html, privacy.html and terms.html with a monitored support email.
2. Review privacy statements against the actual released app behavior, including telemetry, logs, crash reports, cache, and credential storage.
3. Review Terms for your jurisdiction.
4. Deploy the complete folder, including downloads/.
5. Test the Download for Windows button from the live website.

Google OAuth note:
Hosting the pages does not itself complete Google OAuth verification or remove test-user restrictions. Verify authorized-domain and OAuth-scope requirements in Google Cloud Console.
