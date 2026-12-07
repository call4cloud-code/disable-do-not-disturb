# Disable Do Not Disturb once after Windows Autopilot

Windows can automatically enable Do Not Disturb after OOBE. Intune can continue installing applications in the background, but users may not see the notification banners.

This PowerShell solution installs a scheduled task during provisioning and turns off Do Not Disturb once in the signing in user's session. It does not configure a permanent notification policy. Users can enable Do Not Disturb again afterwards.

> **Pilot first.** This is a community workaround that uses undocumented Windows COM interfaces. It is not a supported Intune setting. The script worked on the test device described below, but other Windows builds, device types and enrollment flows require validation.
>
> The included IntuneWin package was generated outside Windows using the compatible ProfileVersion1 container format. It was locally unpacked and verified, but it has not been uploaded to Intune. For production distribution, rebuild it with Microsoft's official Content Prep Tool as described below.

## Contents

```text
AutopilotDND-Package/
  README.md
  Source/
    Disable-DND-Once.ps1
    THIRD-PARTY-NOTICES.txt
  Package/
    Disable-DND-Once.intunewin
  Detection/
    Detect-Installation.ps1
  Tools/
    Test-DND-v2.ps1
    Build-OfficialPackage.ps1
  SHA256SUMS.txt
```

The installer and the manual test utility are unchanged from the earlier versions. Only the source directory is included in the IntuneWin payload. The detection and packaging utilities are separate.

## Why this is useful

The goal is to get users to the desktop sooner and let Intune install the remaining required apps afterwards. Microsoft improved the timing of the IME check in after Autopilot provisioning in September 2026. A check in is not the same as a completed app installation; detection, downloading and installation still take time.

Windows also has an initial quiet period to reduce interruptions after the first sign in. The default automatic Do Not Disturb profile can suppress app installation and restart notification banners at exactly the time those notifications are useful.

Company Portal is another way to keep users informed. Microsoft announced the automatic Company Portal onboarding experience in limited public preview for Windows Autopilot Device Preparation (APDP) at Ignite 2026. This is separate from the DND workaround and is not confirmed for classic Autopilot. The older Company Portal launcher script can open the app on both Autopilot versions, but that is not necessarily the same as the new APDP onboarding progress experience.

## How it works

```mermaid
flowchart TD
    A[Autopilot provisioning] --> B[Install Win32 app as SYSTEM]
    B --> C[Register logon task]
    C --> D[User signs in]
    D --> E[Run script in user context]
    E --> F{Attempted marker exists?}
    F -->|Yes| G[Exit without changes]
    F -->|No| H[Wait for Explorer]
    H --> I{Explorer available?}
    I -->|No| J[Exit and try at next logon]
    I -->|Yes| K[Wait 15 seconds]
    K --> L[Write HKCU attempt marker]
    L --> M[Read profiles and Quiet Moment]
    M --> N[Disable restricted profile if necessary]
    N --> O[Clear active restricted Quiet Moment if needed]
    O --> P[Verify and log result]
```

### Device installation

The installer must run in 64 bit Windows PowerShell 5.1 as SYSTEM or an elevated administrator. It copies itself into Program Files and registers a Task Scheduler logon trigger. It does not attempt to modify the signing in user's notification state while running as SYSTEM.

| Item | Value |
| --- | --- |
| Installed script | `C:\Program Files\AutopilotDND\Disable-DND-Once.ps1` on a default Windows installation |
| Task name | `Autopilot - Disable Do Not Disturb Once` |
| Task path | `\` |
| Trigger | At logon |
| Principal | Builtin Users group, SID `S-1-5-32-545` |
| Run level | Limited |
| Task action | Windows PowerShell with `-RunOnce` |
| Stored credentials | None |
| Restart | Not required |

### User execution

Do Not Disturb is a user setting. The task runs with the signing in user's token, checks for a marker in HKCU and skips SYSTEM, service sessions and known temporary OOBE accounts. A file lock prevents concurrent attempts in the same profile.

The task has no configured logon delay. The script polls for Explorer in its own session every five seconds, for up to ten minutes. Once Explorer is available, it waits another 15 seconds. It writes the `Attempted` marker before initializing the COM interface and changing notification settings.

The script can retry COM initialization and reading up to three times, with five seconds between attempts. It does not repeatedly apply the changes on future sign ins. If Explorer never becomes available, it does not write the marker and can try again at the next sign in. Once an attempt is recorded, failures also prevent another automatic attempt for that user profile.

### Inside the COM code

The embedded C# wrapper keeps the native COM objects inside C# and returns managed values to PowerShell. It creates the QuietHoursSettings local COM server with `CoCreateInstance` in `ole32.dll`.

| Identifier | GUID |
| --- | --- |
| QuietHoursSettings CLSID | `F53321FA-34F8-4B7F-B9A3-361877CB94CF` |
| IQuietHoursSettings | `6BFF4732-81EC-4FFB-AE67-B6C1BC29631F` |
| IQuietMomentsManager | `B0217783-87B7-422C-B902-5C148C14F150` |

The script reads three important pieces of information:

| Property | Meaning |
| --- | --- |
| Selected | The notification profile selected by the user |
| Active | The notification profile currently in effect |
| Moment / MomentId | The active automatic Quiet Moment profile and its reported ID |

The known profiles are:

* `Microsoft.QuietHoursProfile.Unrestricted`
* `Microsoft.QuietHoursProfile.PriorityOnly`
* `Microsoft.QuietHoursProfile.AlarmsOnly`

The script uses `SetUserSelectedProfile()` if the selected profile is restricted. It then reads the state again. If both the effective profile and the automatic Quiet Moment profile are still restricted, it uses `IQuietMomentsManager::TurnOffCurrentlyActiveQuietMoment()` to clear the active rule. It reads the resulting state and verifies that the selected and active profiles are both `Unrestricted`.

The script separately calls `SHQueryUserNotificationState()` from `shell32.dll`. It does not attempt to change the older Shell Quiet Time state. It does not directly edit the CloudStore binary values or restart Explorer or notification services.

## Deploy with Intune

### 1. Create a Win32 application

Extract the outer ZIP to a working folder. In the Intune admin center, go to **Apps > Windows > Add/Create > Windows app (Win32)** and select:

```text
Package\Disable-DND-Once.intunewin
```

Alternatively, generate a package with the official Content Prep Tool (see the rebuild instructions). App metadata, assignments and detection settings must still be configured in Intune; they are not stored in the IntuneWin package.

Suggested app information:

| Setting | Value |
| --- | --- |
| Name | Autopilot - Disable Do Not Disturb Once |
| Description | Installs a logon task to disable Do Not Disturb once per user |
| Publisher | Your organization |
| App version | 1.0 (suggested metadata label) |

### 2. Program settings

Install command (paste as a single line):

```text
%SystemRoot%\Sysnative\WindowsPowerShell\v1.0\powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -File ".\Disable-DND-Once.ps1"
```

Uninstall command (paste as a single line; assumes the default Program Files path):

```text
%SystemRoot%\Sysnative\WindowsPowerShell\v1.0\powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -File "C:\Program Files\AutopilotDND\Disable-DND-Once.ps1" -Uninstall
```

| Setting | Value |
| --- | --- |
| Installer type | Command line |
| Install behavior | System |
| Device restart behavior | No specific action |
| Install time required | 15 minutes (suggested; the installer does not wait for user logon) |
| Return code 0 | Success |
| Requirements | Windows 11, x64 initially; validate other architectures and builds before expanding |
| Dependencies | None specified |

The `Sysnative` path allows the 32 bit IME command launcher to start 64 bit Windows PowerShell. When testing manually in an already 64 bit process, use normal Windows PowerShell or its System32 path instead. Configure signature enforcement according to your organization's security requirements; the supplied scripts are not signed.

### 3. Detection rules

Recommended: **Use a custom detection script** and upload:

```text
Detection\Detect-Installation.ps1
```

| Setting | Value |
| --- | --- |
| Run script as 32 bit process on 64 bit clients | No |
| Enforce script signature check | No for the unsigned lab script |

This checks that the installed script exists and that the expected scheduled task is enabled and has an action pointing to the script with `-RunOnce`. It returns exit code 0 and a string on STDOUT when detected, otherwise exit code 1. The detection helper is new and has not been executed on Windows in this packaging environment.

For a simpler file based rule, use:

| Setting | Value |
| --- | --- |
| Rule type | File |
| Path | `C:\Program Files\AutopilotDND` |
| File or folder | `Disable-DND-Once.ps1` |
| Detection method | File or folder exists |
| Associated with a 32 bit app on 64 bit clients | No |

The file rule does not verify that the scheduled task exists. Neither rule should check the HKCU marker. Intune needs to detect the **device installation** during provisioning, before the user payload runs. A user marker would not be a suitable device ESP detection condition.

### 4. Assign during provisioning

**Classic Windows Autopilot:** assign the app as Required to a pilot device group. Add it to the blocking applications tracked in the device phase of the Enrollment Status Page. Successful device ESP completion should then mean the task is installed before the normal desktop logon.

**Windows Autopilot Device Preparation (APDP):** assign the app as Required to the device security group configured in the APDP policy and select it as one of the apps to install during OOBE. Do not rely on an assignment that only installs after provisioning. Validate that the task is registered before the target logon trigger on your APDP flow; the user may already be authenticated during OOBE.

The scheduled task removes the need to wait for a separate Intune Remediation. It cannot guarantee that no application notifications will be generated before the task finishes. In the lab, the user payload completed around 27 seconds after it began waiting for Explorer.

## Test locally before deployment

In an elevated 64 bit Windows PowerShell session, from the extracted bundle:

```powershell
.\Source\Disable-DND-Once.ps1
Get-ScheduledTask -TaskName 'Autopilot - Disable Do Not Disturb Once'
```

Sign out and sign back in as a test user. Installing the task does not itself execute the user payload for an already signed in user.

For testing without a new logon, run the following in a normal 64 bit Windows PowerShell session belonging to the intended user:

```powershell
& 'C:\Program Files\AutopilotDND\Disable-DND-Once.ps1' -RunOnce
```

If the user has already attempted the change, this command exits without modifying anything. See the reset procedure below if you intentionally want to repeat the test.

### Turn Do Not Disturb on or off manually

The separate `Test-DND-v2.ps1` utility runs in the interactive user's context. It does not use or change the HKCU attempt marker.

```powershell
.\Tools\Test-DND-v2.ps1 Status
.\Tools\Test-DND-v2.ps1 On
.\Tools\Test-DND-v2.ps1 Off
.\Tools\Test-DND-v2.ps1 ClearQuietMoment
```

`On` selects `PriorityOnly`, `Off` selects `Unrestricted`, and `ClearQuietMoment` attempts to clear an active automatic rule. The last action can also affect rules unrelated to OOBE. `Status` reads the profiles and Shell state without making changes.

## Logs and completion marker

Run these commands as the affected user:

```powershell
Get-Content "$env:LOCALAPPDATA\AutopilotDND\Disable-DND-Once.log"
Get-ItemProperty 'HKCU:\Software\AutopilotDND'
```

| Value | Meaning |
| --- | --- |
| Attempted | `1` means the script has already recorded its attempt |
| Status | `Started`, `ProfileOff` or `Failed` |
| AttemptedAt | When the attempt was recorded |
| CompletedAt | When the restricted profiles were verified as off |
| ActiveProfile | The final active profile, when read successfully |
| ShellState | The independent Shell notification state, when read successfully |
| LastError | Error details if a recorded attempt failed |

From an elevated PowerShell session, verify the task and last execution:

```powershell
Get-ScheduledTask -TaskName 'Autopilot - Disable Do Not Disturb Once' |
    Select-Object TaskName, State, Principal, Triggers, Actions
Get-ScheduledTaskInfo -TaskName 'Autopilot - Disable Do Not Disturb Once'
```

If task history is enabled, see Event Viewer under `Microsoft-Windows-TaskScheduler/Operational`. For Win32 installation and detection, check `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\AppWorkload.log` and the other IME logs.

A successful task exit does not necessarily mean DND was changed: the task also returns successfully when an existing marker causes it to skip. Check the user log and marker for the actual result.

## Observed lab results

On December 5, 2026, the scheduled task ran in the user session. The user had selected the Unrestricted profile, but Windows was enforcing PriorityOnly through an automatic Quiet Moment.

| Property | Before | After |
| --- | --- | --- |
| Selected profile | Unrestricted | Unrestricted |
| Active profile | PriorityOnly | Unrestricted |
| Quiet Moment profile | PriorityOnly | Empty |
| Quiet Moment ID | 6 | 6 |
| ClearQuietMoment HRESULT | Not applicable | `0x00000000` |
| Shell state | QUNS_QUIET_TIME (6) | QUNS_QUIET_TIME (6) |

The log started at 13:12:34.263, the clear call returned at 13:12:58.025, and the final state was recorded at 13:13:00.763. That is 26.5 seconds from the first log entry to the final state, not necessarily from the exact time of Windows logon.

The Do Not Disturb icon disappeared. In a subsequent test, an actual IME success toast for a Patch My PC OneDrive Machine Wide update was visible. The older Shell Quiet Time state was still active immediately after the recorded COM operation; it was not measured at the later toast screenshot. These results establish the observed behavior on the test device, not a guarantee of toast delivery on all devices.

The original script's header and comments predate this test and still describe automatic rule clearing as unverified. They were deliberately retained to keep the tested installer byte for byte unchanged.

## Repeat or remove the solution

### Reset one user for another test

In that user's normal session:

```powershell
Remove-Item 'HKCU:\Software\AutopilotDND' -Recurse -Force -ErrorAction SilentlyContinue
& 'C:\Program Files\AutopilotDND\Disable-DND-Once.ps1' -RunOnce
```

Only reset the marker when you want to allow another attempt. The task remains registered for other users. A different user profile gets its own attempt, even if the device has already been used by someone else.

### Uninstall

Remove the Required assignment or use an appropriate Uninstall assignment in Intune to avoid automatic reinstallation. From elevated 64 bit PowerShell:

```powershell
& 'C:\Program Files\AutopilotDND\Disable-DND-Once.ps1' -Uninstall
```

The uninstall switch unregisters the task and removes the installed script. It retains user logs, the HKCU attempt markers and the installation directory. It does not reenable Do Not Disturb or restore previously cleared automatic rules. Users can turn Do Not Disturb on again using Windows Settings or the test utility.

## Rebuild with the official Microsoft tool

Download the Microsoft Win32 Content Prep Tool from its [official repository](https://github.com/microsoft/Microsoft-Win32-Content-Prep-Tool) and extract it to a folder outside the `Source` directory. Run this from the extracted bundle on Windows:

```powershell
.\Tools\Build-OfficialPackage.ps1 -ToolPath 'C:\Tools\IntuneWinAppUtil.exe'
```

Or invoke the Microsoft tool directly from the bundle root:

```powershell
& 'C:\Tools\IntuneWinAppUtil.exe' -c (Resolve-Path '.\Source').Path -s 'Disable-DND-Once.ps1' -o (Join-Path $PWD.Path 'Package-Official') -q
```

The output will be `Package-Official\Disable-DND-Once.intunewin`. The official tool executable is not included in this bundle. Keep the output and tool outside the source directory to avoid packaging them recursively.

### Package verification

The included package is a ZIP container containing an encrypted ZIP payload and `Detection.xml`. It uses AES-256-CBC with PKCS7 padding, HMAC-SHA256 and the ProfileVersion1 metadata layout. Both outer entries use ZIP Store. The ToolVersion metadata uses `1.8.7.0` as a format compatibility value; it does not mean Microsoft's tool was executed.

The package was reopened, its HMAC and IV checked, its payload decrypted, and its plaintext SHA256 digest, size, ZIP integrity, setup filename and all extracted bytes compared with the source files. All checks passed. This is an offline format and integrity check, not a live Intune upload or Windows execution test. Encryption keys are stored inside the package, so do not treat IntuneWin files as a way to conceal secrets.

The `SHA256SUMS.txt` file lists the bundle files (excluding the checksum file itself). Use `Get-FileHash -Algorithm SHA256` to compare files if required.

## Limitations

* The installer uses undocumented COM interfaces. Microsoft can change them at any time. Test after Windows updates and on the Windows builds used by your organization.
* The script is intentionally not limited to Quiet Moment ID 6. That ID was observed on one device; it is not a publicly documented OOBE identifier. The script can turn off a manually selected restricted profile or clear an unrelated active automatic rule on its first attempt.
* The marker means once per local user profile, not once per device or once per enrollment. Removing the profile or marker can permit another attempt. Uninstalling and reinstalling the app does not reset existing markers.
* A task registered after a user's logon may need another logon or a manual user context invocation. An early task is not a guarantee that every notification will be visible.
* The script does not change `QUNS_QUIET_TIME` or override application notification settings. Intune Win32 app assignments must allow the desired notifications.
* No network configuration changes are made directly by the script. Undocumented interface behavior and other possible side effects have not been comprehensively tested.
* The package and new detection/build helpers have not been tested end to end through an Intune tenant in this environment.

## References and credits

* [Faster Required App Delivery After Autopilot](https://patchmypc.com/blog/autopilot-required-apps-no-longer-need-to-wait-60-minutes/)
* [Improving Onboarding Experience: Automatically Launch the Company Portal](https://patchmypc.com/blog/launching-the-company-portal-automatically-after-autopilot/)
* [What's new in Microsoft Intune at Microsoft Ignite](https://techcommunity.microsoft.com/blog/microsoftintuneblog/what%E2%80%99s-new-in-microsoft-intune-at-microsoft-ignite/4570003)
* [Windows notification area and Quiet Time](https://learn.microsoft.com/en-us/windows/win32/shell/notification-area)
* [Windows notification state enumeration](https://learn.microsoft.com/en-us/windows/win32/api/shellapi/ne-shellapi-query_user_notification_state)
* [Windows OOBE and the quiet period](https://learn.microsoft.com/en-us/windows-hardware/customize/desktop/customize-oobe-in-windows-11#reaching-the-desktop-and-the-quiet-period)
* [Microsoft: Add and assign Win32 apps](https://learn.microsoft.com/en-us/intune/app-management/deployment/add-win32)
* [Microsoft: Win32 Content Prep Tool](https://learn.microsoft.com/en-us/intune/app-management/deployment/create-win32-package)
* [Microsoft: Autopilot Device Preparation overview](https://learn.microsoft.com/en-us/autopilot/device-preparation/overview)
* [Rafael Rivera: QuietHours COM interface definitions (MIT)](https://gist.github.com/riverar/085d98ffb1343e92225a10817109b2e3)
* [ElevenForum: Focus Assist and Do Not Disturb toggle scripts](https://www.elevenforum.com/t/focus-assist-do-not-disturb-toggle-scripts-exe.32153/)
* [Creating IntuneWin files with C# by Stephan van Rooij](https://svrooij.io/2023/10/24/create-intunewin-file/) and [New-IntuneWin format notes](https://github.com/ThomasHoins/New-IntuneWin) for the compatible package structure.
