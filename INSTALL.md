# Installing HydroPol2D Studio

You need two things: the installer file for your computer, and your license code. The license code is a long line of text that starts with `HP2D1-`.

## Mac (Apple Silicon)

1. Unzip `HydroPol2D-Studio-macOS-arm64.zip`.
2. Drag **HydroPol2D Studio** into your **Applications** folder.
3. Double-click it. The first time, macOS says it cannot check the app for malicious software. Click **Done**.
4. Open **System Settings › Privacy & Security**. Scroll down to the message about HydroPol2D Studio and click **Open Anyway**. Confirm with your password.
5. The license window opens. Paste your code and click **Activate**.

You only do steps 3 and 4 once.

If you prefer Terminal, this command lets macOS open the app without step 4:

```bash
xattr -dr com.apple.quarantine "/Applications/HydroPol2D Studio.app"
```

## Windows (64-bit)

1. Unzip `HydroPol2D-Studio-Windows-x64.zip` into a folder you keep, for example `Documents\HydroPol2D Studio`.
2. Double-click **HydroPol2D Studio.exe**.
3. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**.
4. The license window opens. Paste your code and click **Activate**.

## About your license

- Your code is personal. It works on any computer you install Studio on: enter the same code on each one. Please do not share it.
- Studio is licensed, not sold. Do not give copies of it to anyone else, offer it as a service, or decompile or change it. The full terms are in `LICENSE.txt`, next to the app in the zip, and the open-source parts of the app and their licenses are listed in `THIRD_PARTY_NOTICES.txt`.
- Studio checks the code on your computer. It does not need the internet for this.
- Studio tells you when fewer than 30 days are left. For a new code, write to Marcus N. Gomes Jr. (marcusnobrega.engcivil@gmail.com).
- To enter a new code, for example a renewal, choose **Help › Change license…**.
- Studio keeps the code here:
  - Mac: `~/Library/Application Support/HydroPol2D Studio/license.txt`
  - Windows: `%APPDATA%\HydroPol2D Studio\license.txt`
- Keep your computer's date correct. Studio refuses to start if the date is set back before the last time you used it.
- A HydroPol2D Case Builder code does not open Studio. Studio has the Case Builder inside (**New model**), under Studio's own code.
- The results of each run record the name on the license and a short fingerprint of the code (in `run_manifest.json`), never the email.

## Uninstalling

Delete **HydroPol2D Studio** from Applications (Mac) or its folder (Windows). Studio also
keeps these, which you can delete when you no longer need them:

| What | Mac | Windows |
|---|---|---|
| License code | `~/Library/Application Support/HydroPol2D Studio/` | `%APPDATA%\HydroPol2D Studio\` |
| Crash reports and error log | `~/Library/Logs/HydroPol2D Studio/` | `%LOCALAPPDATA%\HydroPol2D Studio\Logs\` |
| Downloaded data and tools (can be several GB) | `~/.cache/hydropol2d-case-builder/` | `%USERPROFILE%\.cache\hydropol2d-case-builder\` |
| Window layout and recent models | `~/Library/Preferences/com.hydropol2d.Studio.plist` | Registry: `HKEY_CURRENT_USER\Software\HydroPol2D\Studio` |
| Copernicus and NASA Earthdata logins | Keychain Access: entries named `hydropol2d:…` | Credential Manager: entries named `hydropol2d:…` |
| NASA Earthdata token (if you saved one) | `~/.config/hydropol2d-case-builder/earthdata_token` | `%USERPROFILE%\.config\hydropol2d-case-builder\earthdata_token` |

Your models and results stay in the folders you chose for them.
