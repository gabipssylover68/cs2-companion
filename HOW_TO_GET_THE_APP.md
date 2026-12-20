# Getting the Windows app (no programming needed)

GitHub's free Windows servers build the app for you. One-time setup, about 10 minutes.

1. Create a free account at https://github.com and sign in.
2. Click **+ → New repository**. Name it `cs2-companion`, keep it **Public** (free build minutes), click **Create repository**.
3. Unzip `cs2-companion.zip`. On the new repository page click **uploading an existing file**, drag in **everything inside** the unzipped `cs2-companion` folder
   (including the `.github` folder - if it doesn't upload, enable "Show hidden items" in Explorer), then **Commit changes**.
4. Open the **Actions** tab. If asked, click "I understand my workflows, enable them". Pick **Build Windows app → Run workflow**.
5. Wait ~15-25 minutes. A green tick means success. Click the run, scroll to **Artifacts**, download **CS2-Companion-Windows**.
6. Unzip it. You get:
   - `CS2-Companion-Setup.exe` - installer (Start menu + optional desktop shortcut), or
   - `CS2-Companion-Portable-win64.zip` - unzip anywhere, double-click `cs2-companion.exe`.

Windows SmartScreen may warn because the app isn't code-signed: click **More info → Run anyway**.

**If the run turns red:** open the failed step, copy the last ~40 lines of its log and send them to me. The first build of a new project often needs one or two fixes.
**The build refuses to finish with a tiny catalogue on purpose** - the "Verify catalogue" step fails if the full data didn't download.
