# ROLI Preservation — Download Checklist

**Last link check: 2026-11-28.** Save the original software, documentation, firmware and your legitimately acquired libraries while the vendor infrastructure remains available. Start with account-dependent content, which is most vulnerable to server shutdown.

> Status: **Page** = download/catalog page retrieved; **Redirect** = official endpoint returned a versioned binary URL, but binary transfer was not verified; **Lead** = published link or historical documentation, not confirmed working today; **Account** = requires an authenticated owner-side test. No installers or paid content have been uploaded to this repository. Do not assume that a link returning a page or redirect means the complete binary is available.

## 1. Priority P0 — official desktop installers

Download **both Windows and macOS** builds if possible. Keep original filenames. These stable official links generate temporary signed CDN URLs; do not bookmark the expiring URL.

| Saved? | Product / observed version | Windows | macOS | Evidence |
| --- | --- | --- | --- | --- |
| [ ] | ROLI Connect 1.6.4 | [EXE](https://roli.com/download-connect-win) | [DMG](https://roli.com/download-connect-osx) | Redirect, both |
| [ ] | ROLI Connect alternate API | [Windows](https://api.roli.com/api/v1/product/com.roli.hub/latest/windows64) | [macOS](https://api.roli.com/api/v1/product/com.roli.hub/latest/osx) | Lead |
| [ ] | ROLI Dashboard (4.7.2 previously observed) | [Windows](https://api.roli.com/api/v1/product/com.roli.rolidashboard/latest/windows64) | [macOS](https://api.roli.com/api/v1/product/com.roli.rolidashboard/latest/osx) | Lead; current fetch failed |
| [ ] | Equator v1 1.13.1 | [MSI ZIP](https://api.roli.com/api/v1/product/com.roli.placeholder.equator/latest/windows64) | [MPKG ZIP](https://api.roli.com/api/v1/product/com.roli.placeholder.equator/latest/osx) | Redirect, both |
| [ ] | Cypher2 2.6.1.7 | [EXE](https://api.roli.com/api/v1/product/com.fxpansion.cypher2.stubloader/latest/windows64) | [DMG](https://api.roli.com/api/v1/product/com.fxpansion.cypher2.stubloader/latest/osx) | Redirect, both; may be bootstrap installers |
| [ ] | Strobe2 2.6.1.7 | [EXE](https://api.roli.com/api/v1/product/com.fxpansion.strobe2.stubloader/latest/windows64) | [DMG](https://api.roli.com/api/v1/product/com.fxpansion.strobe2.stubloader/latest/osx) | Redirect, both; may be bootstrap installers |

Sources: [official Connect downloads](https://roli.com/us/static/download-roli-connect), [community discovery of public vendor endpoints](https://www.reddit.com/r/ROLI/comments/1wicll1/direct_links_to_dashboard_connect_equator_cypher2/). Some CDN redirects returned expired signatures or could not be fetched by the research client. Retry the stable endpoint in a normal browser; report actual download results. Installer availability is not proof of license availability.

### Legacy standalone player installers

Official articles historically offered downloadable legacy players. In this check direct support requests redirected to Freshdesk authentication; the installer targets could not be verified.

- [ ] [Equator Player support and installers](https://rolisupport.freshdesk.com/en/support/solutions/articles/36000225887-equator-player-support)
- [ ] [Cypher2 Player support and installers](https://support.roli.com/en/support/solutions/articles/36000224375-cypher2-player-support)
- [ ] [Strobe2 Player support and installers](https://rolisupport.freshdesk.com/en/support/solutions/articles/36000224374-strobe2-player-support)

## 2. Priority P0 — download through ROLI Connect immediately

Use your original ROLI account: [My ROLI](https://my.roli.com/) / [sign in](https://auth.roli.com/signin). Preserve any working installations before signing out or updating. Go to Apps and expand every product to reveal additional downloads. In the sound content section, download all packs you are entitled to. The list below is a collection checklist, not a claim that every product is available to every account.

- [ ] ROLI Studio Player
- [ ] ROLI Studio Drums
- [ ] Equator2
- [ ] Equator2 Library / Factory Library
- [ ] Equator1 Legacy Library
- [ ] Equator v1 and Equator Extended Library
- [ ] Cypher2 and its available content
- [ ] Strobe2 and its available content
- [ ] Equator, Equator2, Cypher2 and Strobe2 Fundamentals, where listed
- [ ] All purchased / bundled soundpacks, including previously acquired NOISE packs if present
- [ ] All factory samples, wavetables, granular instruments, presets, grooves and additional content exposed by Connect
- [ ] ROLI Airwave Player / Control and Hardware Driver, if offered
- [ ] ROLI Connect and Dashboard updates or additional components, if offered
- [ ] Other legitimately acquired ROLI / FXpansion applications, libraries and installers listed under the account
- [ ] Save account entitlement list and receipts privately (never publish personal information or tokens)

Equator2, Studio Player, Airwave and the hardware driver reportedly use a different delivery mechanism from the simple public installer endpoints. No verified standalone download URL is known here. Save the cached full installers and libraries, not just a bootstrap EXE.

Official instructions: [Equator2 additional libraries](https://support.roli.com/en/support/solutions/articles/36000255932-equator2-troubleshooting), [missing instruments](https://rolisupport.freshdesk.com/en/support/solutions/articles/36000582362-missing-equator2-instruments-or-sounds), [Equator Extended Library](https://rolisupport.freshdesk.com/en/support/solutions/articles/36000019241-getting-started-with-equator), [Studio Player samples](https://support.roli.com/en/support/solutions/articles/36000298588-no-sound-from-certain-soundpacks-in-roli-studio-player).

**Important:** ROLI's [official download page](https://roli.com/us/static/download-roli-connect) describes recurring online authorization (every 30 days). Backups of binaries and content do not guarantee future authorization. Preserve purchase evidence and seek an authorized durable offline solution.

## 3. Priority P0 — original mobile apps

### Android NOISE

All three APKMirror download pages were retrieved in this check. The 3.0.5 APK has previously been installed by the project initiator; the starter bundle remains unavailable. Other binaries have not been downloaded or verified by this research check.

| Saved? | Version | Archive page | Listed bytes |
| --- | --- | --- | ---: |
| [ ] | NOISE 3.0.5 beta (16) | [APKMirror](https://www.apkmirror.com/apk/roli/noise/noise-3-0-5-release/noise-3-0-5-android-apk-download/) | 69,249,328 |
| [ ] | NOISE 2.5.1 beta (10) | [APKMirror](https://www.apkmirror.com/apk/roli/noise/noise-2-5-1-release/noise-2-5-1-android-apk-download/) | 72,849,156 |
| [ ] | NOISE 2.2.11 beta (5) | [APKMirror](https://www.apkmirror.com/apk/roli/noise/noise-unreleased-2-2-11-release/noise-unreleased-2-2-11-android-apk-download/) | 65,345,385 |
| [ ] | Additional versions | [All NOISE versions](https://www.apkmirror.com/apk/roli/noise/) | varies |
| [ ] | Alternative source | [APKPure](https://apkpure.net/ru/noise/com.roli.noise/download) | verify independently |

Preserve every original release for comparison. Verify package `com.roli.noise`, version, SHA-256 and signing certificate. See [installation troubleshooting (Shizuku / ADB)](README.md#android-install-the-original-noise-apk).

### Other mobile apps and iOS

- [ ] [ROLI Learn Android (Google Play listing)](https://play.google.com/store/apps/details?id=com.roli.lumi) — historical listing, current availability unverified. If already installed, preserve authorized app data.
- [ ] [ROLI Learn iOS (formerly LUMI Learn)](https://apps.apple.com/us/app/roli-learn-piano-lessons/id1481450834) — historical listing; try acquired-app history.
- [ ] [NOISE iOS, App Store ID 1011132019](https://apps.apple.com/us/app/noise/id1011132019) — missing from ordinary store search; no verified IPA source.
- [ ] [iMazing](https://imazing.com/download) — owner-side app library and backups.
- [ ] [IPATool releases](https://github.com/majd/ipatool/releases/latest) — previously acquired app recovery candidate.
- [ ] [Historical iMazing removed-app recovery guide](https://gist.github.com/minif/473310d7c556caadf4f2ed2d97389574) — untested for NOISE.
- [ ] [Community IPA search](https://www.reddit.com/r/ROLI/comments/1xc4kcn/any_chance_someone_has_an_ios_ipa_file_for_noise/) — no verified installable IPA.

On any device with a working NOISE installation, preserve it and its local soundpacks before updating, deleting, signing out or clearing storage. A normal iOS backup may not include the executable or every downloaded asset. See [iOS recovery](README.md#ios-recover-the-original-app).

## 4. Priority P0 — backup content and cached downloads

Windows paths (some are community leads; consult the official file-location guide for exact per-version paths):

```text
%AppData%\ROLI\ROLI Connect\Downloads\
%AppData%\ROLI\
%LocalAppData%\ROLI\
C:\Users\Public\Documents\ROLI\
C:\Users\Public\Documents\ROLI\Soundpacks\
C:\ProgramData\ROLI\
```

macOS locations to check:

```text
/Users/Shared/ROLI/
~/Library/Application Support/ROLI/
/Library/Application Support/ROLI/
```

Some paths may not exist. Preserve the original directory tree, hidden files, presets, projects, installer caches, `.rpkg` packages, factory libraries and metadata. Review backups for personal credentials before sharing anything. Account secrets and authorization tokens must remain private. Copy rather than move. Repeat the cache backup after each successful download if Connect cleans the cache.

References: [official software file locations](https://support.roli.com/en/support/solutions/articles/36000389148-useful-file-locations), [community backup warning](https://www.reddit.com/r/ROLI/comments/1xi5n41/backup_this_folder_first_pc_appdataroliroli/).

## 5. Priority P1 — firmware, manuals and original source

Save documentation locally as PDF or HTML where permitted. Firmware should be archived without flashing it onto a working device merely for testing.

- [ ] [BLOCKS legacy support](https://support.roli.com/en/support/solutions/folders/36000131060/page/2?url_locale=en)
- [ ] [Legacy NOISE support](https://rolisupport.freshdesk.com/en/support/solutions/36000180638)
- [ ] [Old BLOCKS firmware recovery article (mentions Lightpad 1.1.0 SYX attachment)](https://support.roli.com/en/support/solutions/articles/36000274029-i-m-getting-the-unreachable-due-to-very-old-firmware-error-in-dashboard) — attachment not verified
- [ ] [Seaboard firmware update documentation](https://support.roli.com/en/support/solutions/articles/36000019196-updating-seaboard-rise-firmware)
- [ ] Preserve firmware files legitimately available from Dashboard, including BLOCKS / Seaboard / Lightpad / Control Blocks, if exposed. Record model and version; never assume interchangeable firmware.
- [ ] [Dashboard manual](https://roli.com/us/manuals/dashboard)
- [ ] [Studio Player manual](https://roli.com/eu/manuals/studio-player)
- [ ] [Equator2 PDF manual](https://assets.roli.com/equator2/support/manual/Equator2_User_Manual.pdf) — indexed, binary not downloaded
- [ ] [BLOCKS integration with Studio Player](https://support.roli.com/en/support/solutions/articles/36000383864)
- [ ] [BLOCKS developer FAQ](https://support.roli.com/en/support/solutions/articles/36000019129-blocks-developer-faq)
- [ ] [ROLI GitHub organization](https://github.com/WeAreROLI)
- [ ] [BLOCKS SDK](https://github.com/WeAreROLI/BLOCKS-SDK)
- [ ] [Littlefoot Examples](https://github.com/WeAreROLI/Littlefoot-Examples)
- [ ] [MPE.js](https://github.com/WeAreROLI/mpejs)
- [ ] [GRAB independent configuration — releases](https://github.com/demixme/GRAB/releases/latest)
- [ ] [Surge XT — releases](https://github.com/surge-synthesizer/surge/releases/latest)

Source repository availability and license must be checked individually. For available repositories, preserve Git history and release assets, not only the current source ZIP.

## 6. Priority P1 — community inventories and external archive leads

- [ROLI Vault discussion](https://www.reddit.com/r/ROLI/comments/1xi6zk9/repost_lets_have_a_vault_for_all_the_installers/)
- [Public inventory lead](https://docs.google.com/spreadsheets/d/e/2PACX-1vRZ5aJThmrV0zIrYNd12F9Ssh06GTrditQLfxaopIKY7wV30LSGjrNRWuDpL5mJ3fp6vtFz98GhBMJO/pubhtml)
- [Internet Archive software suite mirror lead](https://archive.org/details/roli-software-suite-mirror-2026) — current access failed in the research tool; files and rights not verified.
- [Official installer link discussion](https://www.reddit.com/r/ROLI/comments/1wicll1/direct_links_to_dashboard_connect_equator_cypher2/) — use vendor links in original post, not unofficial modified binaries in comments.

## 7. Recommended local archive layout

```text
ROLI-Archive/
  installers/
    windows/
    macos/
    android/
    ios/
  content/
    mobile/
    desktop/
    soundpacks/
    factory-libraries/
  firmware/
  documentation/
  source/
  private-backups/
  SHA256.csv
```

Allow substantial disk space; complete factory libraries can take multiple gigabytes. Keep at least two independent copies, preferably including an offline external disk. Preserve original filenames, source URL (stable endpoint), acquisition date, product version, byte size and hash. Keep the private backup folder separate from any shared archive.

### Windows: calculate hashes

Run from PowerShell after copying your files into the archive. Replace the sample root with your actual location.

```powershell
$root = 'D:\ROLI-Archive'
Get-ChildItem -LiteralPath $root -Recurse -File |
  Where-Object { $_.FullName -ne (Join-Path $root 'SHA256.csv') } |
  ForEach-Object {
    [pscustomobject]@{
      Path = $_.FullName.Substring($root.Length + 1)
      Bytes = $_.Length
      SHA256 = (Get-FileHash -LiteralPath $_.FullName -Algorithm SHA256).Hash
    }
  } | Export-Csv -LiteralPath (Join-Path $root 'SHA256.csv') -NoTypeInformation -Encoding UTF8
```

Check Windows EXE/MSI publisher signatures with file Properties → Digital Signatures or `Get-AuthenticodeSignature`. For APKs use `apksigner verify --print-certs`. A hash proves file identity, not trustworthiness. Confirm installers are real binaries rather than saved error/HTML pages. Keep records of failed downloads and try stable endpoints again.

## 8. Recovery tools

- [Shizuku releases](https://github.com/RikkaApps/Shizuku/releases/latest)
- [Install with Options releases](https://github.com/zacharee/InstallWithOptions/releases/latest)
- [Android Platform-Tools](https://developer.android.com/tools/releases/platform-tools)
- [JADX releases](https://github.com/skylot/jadx/releases/latest)
- [Apktool releases](https://github.com/iBotPeaches/Apktool/releases/latest)
- [Ghidra releases](https://github.com/NationalSecurityAgency/ghidra/releases/latest)

See [README](README.md) for research, installation, community contacts, administration, petition and roadmap.

**Preservation is not redistribution permission.** Keep proprietary installers, licensed packs, private backups and receipts in your owner-controlled archive. Publicly share metadata, checksums, documentation and authorized materials; obtain permission before publishing third-party binaries or sound libraries. Do not use cracked or unknown modified installers.
