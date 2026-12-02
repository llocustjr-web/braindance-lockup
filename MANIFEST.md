# Braindance 1.6.2 — MSI manifest (locked up 2026-12-02)

Extracted from the Windows Installer database dump Luke pasted on
2026-12-02. The .msi binary itself is not in Hana's files — this manifest is
the durable record of what that installer contains.

## Product identity
- ProductName: **Braindance**
- ProductVersion: **1.6.2**
- Manufacturer: braindance
- ProductCode: {60E2AE12-3237-45B8-9181-85481C772287}
- UpgradeCode: {974E1B31-B549-5415-86DB-E5340D6F2D5C}
- AppUserModel ID: ai.braindance.app
- Installer built with the WiX Toolset (WixUI_InstallDir dialogs); files
  packed in a cabinet (#app.cab); REINSTALLMODE amus
- Code signing: SSL.com EV Code Signing certificate issued to
  **Braindance Ltd, London, England, GB** (cert window 2025-09-06 →
  2026-09-06); countersignature timestamp 2026-01-29 11:32:34 UTC
- The license page inside the installer is Lorem ipsum placeholder text.

## Main payload
- Braindance.exe (the application; desktop + Start Menu shortcuts, and an
  "Uninstall Braindance" shortcut)
- crashpad_handler.exe (crash reporting)
- decompressor.dll · gracia_sdk.dll · vr.dll
- liblzma.dll 5.6.2.0 · zlib1.dll 1.3.1.0
- openxr_loader.dll 1.1.50.0 (OpenXR — this is the VR build)
- Fonts: Plaid-L.otf, Plaid-M.otf (2.0.0.0)
- ~90 UI PNG assets: wrist menu, controls/gesture guides, passthrough,
  switcher/toggle icon sets, player controls (play/pause/next/prev/rewind),
  lock_on/lock_off, Explainer art

## Install behaviour
- Adds the install location to the system PATH (feature "Environment":
  "Add the install location of the Braindance executable to the PATH
  system environment variable")
- Registry: Software\braindance\Braindance
- Custom action **DownloadAndInvokeBootstrapper**: downloads the Microsoft
  Edge WebView2 runtime from
  https://go.microsoft.com/fwlink/p/?LinkId=2124703 and installs it
  silently (/silent /install)
- Custom action **RunLogMsiName** (`cmd /c powershell -EncodedCommand … >
  "[INSTALLDIR]log.txt"`): the decoded script enumerates running
  msiexec.exe processes, pulls the source .msi filename out of the command
  line, and writes that filename to log.txt in the install folder.
  Logging only — nothing else in it.
