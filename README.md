<p align="center">
  <img src="assets/revival-mark.svg" width="132" height="132" alt="Revival — original sound-wave emblem">
</p>

<h1 align="center">ROLI Revival</h1>

<p align="center"><strong>Keep the music alive. Bring NOISE back.</strong></p>
<p align="center">Preserve the instruments. Restore the sounds. Rebuild the experience.</p>

<p align="center">
  <a href="DOWNLOADS.md">Download &amp; preserve</a> ·
  <a href="#start-here">Quick start</a> ·
  <a href="#project-progress">Progress</a> ·
  <a href="#table-of-contents">Contents</a> ·
  <a href="https://github.com/roli-revival-org">GitHub organization</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#how-to-contribute">Contribute</a>
</p>

---

**Great instruments deserve a future beyond the servers that once powered them.** If you ever lost yourself in the expressive touch of a Seaboard, the glow of a Lightpad or the grooves of NOISE, this project is for you. Let's bring that experience back together — and build a future in which our instruments never depend on a single company to make music.

This is an independent, community-driven preservation and revival initiative for ROLI NOISE and the BLOCKS ecosystem. It is not an official ROLI project. The emblem is an original project graphic, not a ROLI logo.

> **Research snapshot: 2026-11-28 · Early research / preservation.** We have a documented Android installation workaround, but the original NOISE first-run sound bundle is still blocked in our test. No working revival release, compatible backend, recovered mobile soundpack archive or iOS IPA is provided here yet.

## Table of contents

- [Download and preservation checklist (DOWNLOADS.md)](DOWNLOADS.md)
- [Project progress](#project-progress)
- [Start here](#start-here)
- [Next milestones](#next-milestones)
- [Help wanted — every contribution counts](#help-wanted--every-contribution-counts)
- [Why this project exists](#why-this-project-exists)
- [Current status](#current-status)
- [Community and coordination](#community-and-coordination)
  - [Specific people and leads](#specific-people-and-leads)
- [ROLI Revival GitHub organization](#roli-revival-github-organization)
  - [Key repositories](#key-repositories)
  - [All public repositories](#all-public-repositories)
- [Official services, desktop recovery and administration contacts](#official-services-desktop-recovery-and-administration-contacts)
  - [Desktop software download links](#desktop-software-download-links)
  - [Urgent owner-side test: recover purchased sounds through ROLI Connect](#urgent-owner-side-test-recover-purchased-sounds-through-roli-connect)
  - [Administration, official outreach and possibility of rescue](#administration-official-outreach-and-possibility-of-rescue)
- [Android: install the original NOISE APK](#android-install-the-original-noise-apk)
  - [Original releases](#original-releases)
  - [Why normal installation fails](#why-normal-installation-fails)
  - [Method A: Shizuku + Install with Options (no PC or root required)](#method-a-shizuku--install-with-options-no-pc-or-root-required)
    - [Xiaomi / Redmi / POCO: INSTALL_FAILED_USER_RESTRICTED](#xiaomi--redmi--poco-install_failed_user_restricted)
  - [Method B: ADB from a computer](#method-b-adb-from-a-computer)
  - [Safety and diagnostics](#safety-and-diagnostics)
- [Connect and play without NOISE](#connect-and-play-without-noise)
  - [Within NOISE](#within-noise)
  - [Android alternatives](#android-alternatives)
  - [iOS and desktop alternatives](#ios-and-desktop-alternatives)
- [Preserve mobile soundpacks](#preserve-mobile-soundpacks)
  - [Potential sources](#potential-sources)
  - [Desktop paths to investigate](#desktop-paths-to-investigate)
  - [Inventory schema](#inventory-schema)
  - [Preservation steps for existing devices](#preservation-steps-for-existing-devices)
- [iOS: recover the original app](#ios-recover-the-original-app)
  - [Recovery A: previous App Store acquisition](#recovery-a-previous-app-store-acquisition)
  - [Recovery B: iMazing](#recovery-b-imazing)
  - [Recovery C: IPATool](#recovery-c-ipatool)
  - [Recovery D: existing iPhones and backups](#recovery-d-existing-iphones-and-backups)
- [Technical research](#technical-research)
  - [Track A — application inventory and Android modernization](#track-a--application-inventory-and-android-modernization)
  - [Track B — backend and network research](#track-b--backend-and-network-research)
  - [Research toolchain](#research-toolchain)
- [Proposed backend and offline architecture](#proposed-backend-and-offline-architecture)
  - [Principles](#principles)
  - [Proposed minimal milestones](#proposed-minimal-milestones)
- [Related open-source projects](#related-open-source-projects)
  - [Related hardware preservation](#related-hardware-preservation)
- [Roadmap](#roadmap)
  - [Phase 0 — community and evidence (P0)](#phase-0--community-and-evidence-p0)
  - [Phase 1 — original assets and offline playback (P0)](#phase-1--original-assets-and-offline-playback-p0)
  - [Phase 2 — backend interoperability (P0/P1)](#phase-2--backend-interoperability-p0p1)
  - [Phase 3 — Android (P1)](#phase-3--android-p1)
  - [Phase 4 — iOS (P1)](#phase-4--ios-p1)
  - [Phase 5 — complete expressive workflow and ecosystem (P1/P2)](#phase-5--complete-expressive-workflow-and-ecosystem-p1p2)
  - [Phase 6 — sustainable releases (P2)](#phase-6--sustainable-releases-p2)
- [Testing and acceptance criteria](#testing-and-acceptance-criteria)
  - [Minimum viable revival](#minimum-viable-revival)
  - [Full original-workflow target](#full-original-workflow-target)
  - [Initial device matrix](#initial-device-matrix)
- [How to contribute](#how-to-contribute)
  - [Message for the community](#message-for-the-community)
- [Preservation and licensing](#preservation-and-licensing)

---

## Project progress

**`██░░░░░░░░░░░░░░░░░░` 5/54 roadmap tasks complete (9.3%)**

Current focus: **preserve assets while available, recover the original starter bundle, and prove offline playback.**

| Phase | Completed tasks | Progress | Current status | Tracking issue |
| --- | ---: | --- | --- | --- |
| 0 · Community & evidence | 5/10 | `██████████░░░░░░░░░░` | Research underway | [#1](https://github.com/lgg/roli-revival/issues/1) |
| 1 · Soundpacks & offline playback | 0/9 | `░░░░░░░░░░░░░░░░░░░░` | Critical blocker: starter bundle | [#2](https://github.com/lgg/roli-revival/issues/2) |
| 2 · Backend interoperability | 0/8 | `░░░░░░░░░░░░░░░░░░░░` | Awaiting protocol evidence | [#3](https://github.com/lgg/roli-revival/issues/3) |
| 3 · Android modernization | 0/8 | `░░░░░░░░░░░░░░░░░░░░` | Legacy install works; modernization pending | [#4](https://github.com/lgg/roli-revival/issues/4) |
| 4 · iOS recovery | 0/6 | `░░░░░░░░░░░░░░░░░░░░` | IPA wanted | [#5](https://github.com/lgg/roli-revival/issues/5) |
| 5 · Full expressive workflow | 0/8 | `░░░░░░░░░░░░░░░░░░░░` | Planned | [#6](https://github.com/lgg/roli-revival/issues/6) |
| 6 · Sustainable releases | 0/5 | `░░░░░░░░░░░░░░░░░░░░` | Planned | [#7](https://github.com/lgg/roli-revival/issues/7) |

This is a manually maintained snapshot of the detailed [roadmap checkboxes](#roadmap), not a percentage of code coverage, feature completeness or a release estimate. Tasks are counted equally; completing research and documentation does not mean the app has been restored. Update these counts whenever roadmap checkboxes change.

## Start here

| What you can do today | Where to go |
| --- | --- |
| **Install the original Android NOISE APK** | [Step-by-step installation guide](#android-install-the-original-noise-apk) — owner-tested on Redmi Note 12S with legacy SDK / Xiaomi installation troubleshooting. The starter bundle still fails to download. |
| **Try playing your Seaboard without NOISE** | [Bluetooth MIDI and alternative synths](#connect-and-play-without-noise) — candidate ways to play via standard MIDI/MPE; not all combinations have been owner-tested. |
| **Save official software and your purchased content** | [DOWNLOADS.md](DOWNLOADS.md) — Windows/macOS installers, APKs, firmware/documentation leads, local backup paths and link status. Current authenticated downloads need verification. |
| **Preserve an old working phone** | [Soundpack preservation](#preserve-mobile-soundpacks) and [iOS recovery](#ios-recover-the-original-app) — do not uninstall, clear data or update the sole working installation. |
| **Explore preserved source code** | [ROLI Revival GitHub organization](https://github.com/roli-revival-org) — public forks and issue trackers for community development. |
| **Join the rescue effort** | [Community and coordination](#community-and-coordination) · [Open an issue](https://github.com/lgg/roli-revival/issues/new) · [Preservation petition](https://www.change.org/p/keep-roli-software-and-purchased-sound-libraries-alive). |

## Next milestones

| Priority | Next step | Success looks like |
| --- | --- | --- |
| P0 | Preserve the remaining downloads and connect with ROLI Vault / existing owners | Verified installer and asset inventory with versions, hashes and provenance |
| P0 | Recover an authorized original mobile starter bundle | Known-good local bundle and documented file layout |
| P0 | Reproduce offline startup and original instrument playback | First sound played in NOISE without vendor services |
| P0 | Investigate desktop purchase recovery and mobile/desktop compatibility | Reproducible recovery results for legitimately acquired packs |
| P0/P1 | Document essential API behavior and test local import | Evidence-based decision on whether a compatible backend is required |
| P1 | Recover iOS app/data and modernize Android | Device compatibility matrix and a sustainable client path |

## Help wanted — every contribution counts

- **Own a working NOISE installation?** Preserve it first. Report your device, app version, offline behavior and soundpack names. Do not post private backups or paid assets.
- **Have old installers, manuals or purchased libraries?** Record their versions, sizes and SHA-256 hashes and help maintain the [download inventory](DOWNLOADS.md).
- **Develop audio, Android, iOS or backend software?** Pick a [roadmap](#roadmap) task, document what you can reproduce, and share a minimal test or independently written implementation.
- **Know the ROLI community or former maintainers?** Help coordinate with existing projects and request an authorized preservation release.
- **Just love these instruments?** Share this repository, sign the [community petition](https://www.change.org/p/keep-roli-software-and-purchased-sound-libraries-alive), and tell us what you miss about NOISE.

Start with a [GitHub issue](https://github.com/lgg/roli-revival/issues/new), a documentation pull request, or an issue in the [organization's relevant fork](#roli-revival-github-organization). You do not need to be a developer to help.

---

## Why this project exists

ROLI NOISE offered a uniquely approachable mobile workflow: connect Seaboard Block, Lightpad Block and Control Blocks over Bluetooth, select expressive instruments, play melodies and chords, create grooves, record loops and perform. Many customers also purchased additional soundpacks.

Seaboard's five dimensions of touch are central to this experience:

| Dimension | Musical expression |
| --- | --- |
| Strike | Initial touch velocity |
| Press | Continuous pressure |
| Glide | Horizontal movement / pitch expression |
| Slide | Vertical movement / timbral expression |
| Lift | Release velocity |

MIDI Polyphonic Expression (MPE) permits independent expression for individual notes. Standard MIDI/MPE support means that the hardware can still be used with other compatible instruments, but this does not replace the original NOISE workflow, sounds or purchases.

NOISE is no longer discoverable in the usual mobile store searches for the project initiator. The archived Android app can be installed, but its initial sound bundle cannot be downloaded in the reported test. Existing installations may still work with locally stored assets. The objective is to preserve these installations before their files disappear.

The original ROLI business underwent restructuring in 2021; its successor, Luminary ROLI Limited, is now listed as **In Administration** in the UK company register (appointment reported on 20 October 2026; notice published on 23 October). Administration is not the same as completed liquidation. This makes long-term software preservation particularly urgent. We do not know why individual assets or apps were withdrawn or whether the rights will be transferred.

Background:
- [UK Companies House — Luminary ROLI Limited](https://find-and-update.company-information.service.gov.uk/company/13407346)
- [Official filing history](https://find-and-update.company-information.service.gov.uk/company/13407346/filing-history)
- [WIRED — reporting on ROLI's collapse](https://www.wired.com/story/roli-has-fallen-apart-and-left-customers-holding-the-bag/) (press lead)
- [Community petition to preserve ROLI software and purchased libraries](https://www.change.org/p/keep-roli-software-and-purchased-sound-libraries-alive) (community initiative)
- [2024 discussion requesting an API/source release](https://www.reddit.com/r/ROLI/comments/1fhizgu/free_the_music_are_you_sure/) (community lead)
- [ROLI MPE overview](https://roli.com/mpe)

## Current status

| Workstream | Status / evidence |
| --- | --- |
| Android APK | **Available**; APKMirror lists original ROLI-signed releases |
| Installation on modern Android | **Owner-tested:** installation succeeded on a Redmi Note 12S after troubleshooting legacy SDK and vendor restrictions; exact OS build and APK hash still needed |
| First launch / sound bundle | **Blocked in owner test:** initial sound bundle cannot be downloaded |
| Original iOS IPA | **Wanted:** no installable file verified; community search ongoing |
| Mobile base bundle and purchased soundpacks | **Wanted:** existing installations and archives are leads, not a verified complete collection |
| Desktop soundpacks | **Lead:** documented local directories and historical purchase migration reports; mobile compatibility unknown |
| NOISE backend | **Research needed:** no working public replacement identified |
| Modernized Android client | **Research needed:** no working public fork identified |
| BLOCKS configuration | **Related working code:** GRAB and official SDKs; not a full NOISE replacement |
| Independent mobile replacement | **Community-reported experiments:** no verified complete release |
| Community | Reddit, Discord invitations and a collective archival initiative identified |

Evidence categories used here: **owner-tested**, **documented**, **community-reported**, **proposed**, **unknown**. A link to a discussion is not proof that a downloadable artifact or a working implementation exists.

## Community and coordination

Start here before duplicating work:

| Resource | What it is / next action |
| --- | --- |
| [r/ROLI](https://www.reddit.com/r/ROLI/) | Main public owner community; introduce this project and ask for collaborators |
| [Life after ROLI.com](https://www.reddit.com/r/ROLI/comments/1vjv3m7/life_after_rolicom/) | Community discussion of long-term hardware and software preservation |
| [Discord invitation from the above thread](https://discord.gg/ZcrSfsfjR) | Potential coordination server; invitation validity and internal activity not verified |
| [Additional Discord invitation lead](https://discord.gg/B9Ce2gWkH) | Previously reported invitation; not independently verified |
| [ROLI Vault / collective installer archive](https://www.reddit.com/r/ROLI/comments/1xi6zk9/repost_lets_have_a_vault_for_all_the_installers/) | Community effort to catalogue installers, soundpacks and mobile apps, including NOISE |
| [Vault spreadsheet lead](https://docs.google.com/spreadsheets/d/e/2PACX-1vRZ5aJThmrV0zIrYNd12F9Ssh06GTrditQLfxaopIKY7wV30LSGjrNRWuDpL5mJ3fp6vtFz98GhBMJO/pubhtml) | Reported public inventory; contents and access still need verification |
| [NOISE / LUMI Learn IPA search](https://www.reddit.com/r/ROLI/comments/1xc4kcn/any_chance_someone_has_an_ios_ipa_file_for_noise/) | Direct contact point for owners of existing iOS installations and developers of replacements |
| [NOISE on Android](https://www.reddit.com/r/ROLI/comments/1c0xgp7/roli_noise_app_on_android/) | Legacy installation and soundpack recovery leads |
| [Hardware reverse-engineering discussion](https://www.reddit.com/r/ROLI/comments/1w76w8y/jailbreak_your_roli_gear/) | Discussion of independent configuration and hardware support |

### Specific people and leads

- **u/SquidgyB** and **u/tiagoclpereira** in the [IPA thread](https://www.reddit.com/r/ROLI/comments/1xc4kcn/any_chance_someone_has_an_ios_ipa_file_for_noise/): one reported having old iPhones with NOISE and plans to recover relevant files; the other reported developing a replacement using desktop applications and the Android APK as references. Neither report establishes a released, working product. Ask whether there is a repository, format documentation or a collaboration channel.
- **u/Quantum_Crusher** was identified in earlier research as a ROLI Vault organizer; confirm attribution in the archive thread and ask whether the mobile starter bundle is in the inventory.
- An earlier report in the Android discussion suggested that an owner had downloaded soundpacks and could investigate their recovery. Exact comment and recovered files have not yet been verified; follow up in the thread.
- [GRAB maintainers](https://github.com/demixme/GRAB/issues): coordinate protocol and device configuration research rather than implementing the same functionality twice.

## ROLI Revival GitHub organization

**[roli-revival-org](https://github.com/roli-revival-org) — community source-code preservation and development workspace.**

Alongside this central research repository, the organization maintains public forks of historical ROLI repositories and related open-source projects so the community can preserve source history, investigate compatibility, and coordinate fixes even if original upstream repositories become unavailable. GitHub Issues have been enabled across the forks by the project organizer (owner report); this does not mean historical upstream issue threads have been imported.

- [Browse all organization repositories](https://github.com/orgs/roli-revival-org/repositories)
- [Open issues across the organization](https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Aroli-revival-org)
- [Central research and roadmap issues](https://github.com/lgg/roli-revival/issues)

Use the central repository for cross-project research, preservation requests and coordination. Use an individual fork's issue tracker for reproducible bugs, compatibility work, build fixes and implementation proposals specific to that codebase. Link upstream issues where relevant; respect the original licenses and attribution.

### Key repositories

| Community fork | Issue tracker |
| --- | --- |
| [BLOCKS-SDK](https://github.com/roli-revival-org/BLOCKS-SDK) | [Issues](https://github.com/roli-revival-org/BLOCKS-SDK/issues) |
| [Littlefoot-Examples](https://github.com/roli-revival-org/Littlefoot-Examples) | [Issues](https://github.com/roli-revival-org/Littlefoot-Examples/issues) |
| [mpejs](https://github.com/roli-revival-org/mpejs) | [Issues](https://github.com/roli-revival-org/mpejs/issues) |
| [SeaboardAPI](https://github.com/roli-revival-org/SeaboardAPI) | [Issues](https://github.com/roli-revival-org/SeaboardAPI/issues) |
| [roli_blocks_basics](https://github.com/roli-revival-org/roli_blocks_basics) | [Issues](https://github.com/roli-revival-org/roli_blocks_basics/issues) |
| [MIDIApps](https://github.com/roli-revival-org/MIDIApps) | [Issues](https://github.com/roli-revival-org/MIDIApps/issues) |
| [midievents](https://github.com/roli-revival-org/midievents) | [Issues](https://github.com/roli-revival-org/midievents/issues) |
| [GRAB](https://github.com/roli-revival-org/GRAB) | [Issues](https://github.com/roli-revival-org/GRAB/issues) |
| [surge](https://github.com/roli-revival-org/surge) | [Issues](https://github.com/roli-revival-org/surge/issues) |
| [MPE-Sound-Module](https://github.com/roli-revival-org/MPE-Sound-Module) | [Issues](https://github.com/roli-revival-org/MPE-Sound-Module/issues) |
| [JUCE-fork](https://github.com/roli-revival-org/JUCE-fork) | [Issues](https://github.com/roli-revival-org/JUCE-fork/issues) |
| [pluginval](https://github.com/roli-revival-org/pluginval) | [Issues](https://github.com/roli-revival-org/pluginval/issues) |

### All public repositories

**31 public repositories** discovered through GitHub on 2026-11-28. This is a snapshot; use the organization repository list for the latest inventory. Fork availability does not establish buildability or active maintenance.

<details>
<summary>Show the complete repository and issue tracker directory</summary>

| Repository | Issue tracker |
| --- | --- |
| [BLOCKS-SDK](https://github.com/roli-revival-org/BLOCKS-SDK) | [Issues](https://github.com/roli-revival-org/BLOCKS-SDK/issues) |
| [expo](https://github.com/roli-revival-org/expo) | [Issues](https://github.com/roli-revival-org/expo/issues) |
| [expo-gl](https://github.com/roli-revival-org/expo-gl) | [Issues](https://github.com/roli-revival-org/expo-gl/issues) |
| [gl-react](https://github.com/roli-revival-org/gl-react) | [Issues](https://github.com/roli-revival-org/gl-react/issues) |
| [GRAB](https://github.com/roli-revival-org/GRAB) | [Issues](https://github.com/roli-revival-org/GRAB/issues) |
| [JUCE-fork](https://github.com/roli-revival-org/JUCE-fork) | [Issues](https://github.com/roli-revival-org/JUCE-fork/issues) |
| [JUCEUnrealBridge](https://github.com/roli-revival-org/JUCEUnrealBridge) | [Issues](https://github.com/roli-revival-org/JUCEUnrealBridge/issues) |
| [libfixmath](https://github.com/roli-revival-org/libfixmath) | [Issues](https://github.com/roli-revival-org/libfixmath/issues) |
| [Littlefoot-Examples](https://github.com/roli-revival-org/Littlefoot-Examples) | [Issues](https://github.com/roli-revival-org/Littlefoot-Examples/issues) |
| [meta-juce](https://github.com/roli-revival-org/meta-juce) | [Issues](https://github.com/roli-revival-org/meta-juce/issues) |
| [MIDIApps](https://github.com/roli-revival-org/MIDIApps) | [Issues](https://github.com/roli-revival-org/MIDIApps/issues) |
| [midievents](https://github.com/roli-revival-org/midievents) | [Issues](https://github.com/roli-revival-org/midievents/issues) |
| [MPE-Sound-Module](https://github.com/roli-revival-org/MPE-Sound-Module) | [Issues](https://github.com/roli-revival-org/MPE-Sound-Module/issues) |
| [mpejs](https://github.com/roli-revival-org/mpejs) | [Issues](https://github.com/roli-revival-org/mpejs/issues) |
| [nock](https://github.com/roli-revival-org/nock) | [Issues](https://github.com/roli-revival-org/nock/issues) |
| [node-winreg](https://github.com/roli-revival-org/node-winreg) | [Issues](https://github.com/roli-revival-org/node-winreg/issues) |
| [pluginval](https://github.com/roli-revival-org/pluginval) | [Issues](https://github.com/roli-revival-org/pluginval/issues) |
| [poky](https://github.com/roli-revival-org/poky) | [Issues](https://github.com/roli-revival-org/poky/issues) |
| [project-name-generator](https://github.com/roli-revival-org/project-name-generator) | [Issues](https://github.com/roli-revival-org/project-name-generator/issues) |
| [react-dimensions](https://github.com/roli-revival-org/react-dimensions) | [Issues](https://github.com/roli-revival-org/react-dimensions/issues) |
| [react-native-static-safe-area-insets](https://github.com/roli-revival-org/react-native-static-safe-area-insets) | [Issues](https://github.com/roli-revival-org/react-native-static-safe-area-insets/issues) |
| [react-native-unity-view](https://github.com/roli-revival-org/react-native-unity-view) | [Issues](https://github.com/roli-revival-org/react-native-unity-view/issues) |
| [react-native-unity-view-1](https://github.com/roli-revival-org/react-native-unity-view-1) | [Issues](https://github.com/roli-revival-org/react-native-unity-view-1/issues) |
| [react-native-webgl](https://github.com/roli-revival-org/react-native-webgl) | [Issues](https://github.com/roli-revival-org/react-native-webgl/issues) |
| [react-navigation](https://github.com/roli-revival-org/react-navigation) | [Issues](https://github.com/roli-revival-org/react-navigation/issues) |
| [regl-1](https://github.com/roli-revival-org/regl-1) | [Issues](https://github.com/roli-revival-org/regl-1/issues) |
| [roli_blocks_basics](https://github.com/roli-revival-org/roli_blocks_basics) | [Issues](https://github.com/roli-revival-org/roli_blocks_basics/issues) |
| [SeaboardAPI](https://github.com/roli-revival-org/SeaboardAPI) | [Issues](https://github.com/roli-revival-org/SeaboardAPI/issues) |
| [serial-to-alsa](https://github.com/roli-revival-org/serial-to-alsa) | [Issues](https://github.com/roli-revival-org/serial-to-alsa/issues) |
| [surge](https://github.com/roli-revival-org/surge) | [Issues](https://github.com/roli-revival-org/surge/issues) |
| [XcodeEditor](https://github.com/roli-revival-org/XcodeEditor) | [Issues](https://github.com/roli-revival-org/XcodeEditor/issues) |

</details>

## Official services, desktop recovery and administration contacts

See [DOWNLOADS.md](DOWNLOADS.md) for the full Windows/macOS direct installer inventory (including Equator v1, Cypher2 and Strobe2), mobile APKs, account-only content, firmware, manuals, local backup paths and link verification status.

**Status snapshot: 2026-11-28.** A public HTML page being retrievable does not prove that its authentication, entitlement, download or support backend works. The following are public endpoints and documented recovery options; authenticated tests are still needed.

| Service | Observed status / useful link |
| --- | --- |
| [ROLI website](https://roli.com/) | Public page retrievable; commerce and support continuity not assured |
| [My ROLI](https://my.roli.com/) | Login/register landing page retrievable; account functionality untested |
| [ROLI Auth](https://auth.roli.com/signin) | Login form indexed/retrievable; successful authentication untested |
| [ROLI Connect downloads](https://roli.com/us/static/download-roli-connect) | Public page retrievable; download links redirect to versioned installers, binary transfer unverified |
| [ROLI Start](https://roli.com/us/static/start) | Setup and product documentation lead |
| [ROLI Support](https://support.roli.com/) / [Freshdesk mirror](https://rolisupport.freshdesk.com/) | Knowledge base articles retrievable; staff response not guaranteed |
| [Official support forum](https://support.roli.com/support/discussions) | Historical forum linked from My ROLI; direct fetch failed in this check |
| [Support login](https://support.roli.com/en/support/login) / [ticket form](https://support.roli.com/support/tickets/new) | Official support routes; ticket handling not verified |
| [BLOCKS developer FAQ](https://support.roli.com/en/support/solutions/articles/36000019129-blocks-developer-faq) | Officially recommends the JUCE forum for BLOCKS SDK questions |
| [JUCE forum](https://forum.juce.com/) | Relevant developer community; not a guarantee of ROLI staff involvement |
| [ROLI GitHub organization](https://github.com/WeAreROLI) | Historical source and public repository contributors |
| [Poly Expression ROLI forum](https://community.polyexpression.com/c/roli/11) | Independent MPE and ROLI community |
| [Poly Expression administration discussion](https://community.polyexpression.com/t/roli-in-very-serious-financial-trouble-again-roland-lamb-removed/2566) | Community reports of service interruptions |
| [ROLI Learn iOS listing](https://apps.apple.com/us/app/roli-learn-piano-lessons/id1481450834) | Historical store listing indexed; current installation not verified, third-party archive reports removal in October |
| [ROLI Learn Android listing](https://play.google.com/store/apps/details?id=com.roli.lumi) | Historical store listing indexed; install, login and lessons untested |
| Official ROLI Discord | Reported offline by MusicTech in November; separate community Discord invitations above are not official |

### Desktop software download links

Prefer official publisher URLs, verify digital signatures and record hashes after download. The following links are public installer redirects; the research check could retrieve the redirect targets but could not download the binary files. Do not confuse installer availability with a valid software license.

| Software | Windows | macOS |
| --- | --- | --- |
| ROLI Connect (1.6.4, documented release 2025-12-11) | [Official installer](https://roli.com/download-connect-win) | [Official installer](https://roli.com/download-connect-osx) |
| ROLI Connect (alternate API) | [Windows](https://api.roli.com/api/v1/product/com.roli.hub/latest/windows64) | [macOS](https://api.roli.com/api/v1/product/com.roli.hub/latest/osx) |
| ROLI Dashboard (Windows redirect showed 4.7.2) | [Windows](https://api.roli.com/api/v1/product/com.roli.rolidashboard/latest/windows64) | [macOS](https://api.roli.com/api/v1/product/com.roli.rolidashboard/latest/osx) |

Further official CDN links for Equator v1, Cypher2 and Strobe2 were reported in [this community installer inventory](https://www.reddit.com/r/ROLI/comments/1wicll1/direct_links_to_dashboard_connect_equator_cypher2/). The same post explains that Equator2, Studio Player, Airwave and the hardware driver use another delivery mechanism. It also points to an [Internet Archive mirror](https://archive.org/details/roli-software-suite-mirror-2026); availability, authenticity and redistribution permission of the mirror have not been verified. Prefer vendor downloads and authorized backups.

Documentation:
- [ROLI Connect release version](https://rolisupport.freshdesk.com/en/support/solutions/articles/36000423982-check-roli-connect-is-up-to-date)
- [Getting started with ROLI Connect](https://support.roli.com/en/support/solutions/articles/36000368139-getting-started-with-roli-connect)
- [ROLI Dashboard manual](https://roli.com/us/manuals/dashboard)
- [ROLI Studio Player manual](https://support.roli.com/en/support/solutions/articles/36000129214-roli-studio-player)
- [Soundpack installation troubleshooting](https://support.roli.com/en/support/solutions/articles/36000298588-no-sound-from-certain-soundpacks-in-roli-studio-player)
- [Studio / Equator2 authorization troubleshooting](https://support.roli.com/en/support/solutions/articles/36000342306-roli-studio-equator2-fails-to-authorise)
- [Legacy product and NOISE knowledge base](https://rolisupport.freshdesk.com/en/support/solutions/36000180638)

### Urgent owner-side test: recover purchased sounds through ROLI Connect

1. Preserve any existing ROLI installations, licenses, installers and local asset directories before updating or signing out.
2. Try signing in at My ROLI or the official authentication page using the **original** ROLI account. Do not create a new account as a substitute for existing entitlements.
3. Download ROLI Connect from the official page or direct Windows/macOS link and install on a supported desktop. If a working older installation exists, use a separate test machine rather than replacing it.
4. Sign in to Connect and inspect registered hardware, Apps and available sound content. Check ROLI Studio Player and the original purchased pack names. Register only legitimately owned unregistered hardware if necessary.
5. If downloads work, save authorized installers, cached packages, local soundpacks, metadata and purchase evidence separately. Record hashes and test playback offline; keep personal data private.
6. Record login, entitlement lookup, individual downloads, installation and offline playback as distinct pass/fail results. Report errors without credentials or session tokens.

[August 2026 owner reports](https://www.reddit.com/r/ROLI/comments/1vr4j7m/roli_connect/) describe successful desktop software downloads. More recent [Connect discussion](https://www.reddit.com/r/ROLI/comments/1xcdnzt/roli_connect/) and [support complaints](https://www.reddit.com/r/ROLI/comments/1wrl0f7/how_to_register_my_product_support_havent_replied/) indicate uncertainty about registration, support and ongoing operation. No successful current account test has been performed by this project.

**Critical dependency:** the official Connect download page says desktop software such as Equator2 and Studio Player must renew online authorization every 30 days. Archiving installers alone is therefore not a complete preservation solution. Ask rights holders for a durable authorized offline license or preservation release.

### Administration, official outreach and possibility of rescue

- [Companies House company record](https://find-and-update.company-information.service.gov.uk/company/13407346) confirms Luminary ROLI Limited remains in administration as of the snapshot. [Filing history](https://find-and-update.company-information.service.gov.uk/company/13407346/filing-history) records an administrator appointment filing dated 3 November 2026.
- [Administration notice summary](https://www.k2-partners.com/publications/5236031) identifies joint administrators **Damian Webb and Joe Barry, RSM UK Restructuring Advisory LLP**, appointed 20 October 2026; case manager **Samir Akram**. [RSM UK contact](https://www.rsmuk.com/contact-us) and the official filings are appropriate professional routes. [The Gazette notice](https://www.thegazette.co.uk/notice/5236031) was identified but its direct page timed out during this check.
- [WIRED, 3 November 2026](https://www.wired.com/story/roli-has-fallen-apart-and-left-customers-holding-the-bag/) reported that the founder registered a new company, Instrumental Intelligence, in August. This is a potential lead, **not evidence of an asset acquisition, confirmed buyer or commitment to restore support**.
- [MusicTech coverage](https://musictech.com/news/industry/roli-enters-administration/) reports the administration, customer difficulties and official Discord shutdown.
- [ROLI's 2021 restructuring announcement](https://roli.com/blog/roli-reforms-as-luminary-what-you-need-to-know) is useful historical context regarding promised continuity.
- [Community preservation petition](https://www.change.org/p/keep-roli-software-and-purchased-sound-libraries-alive) asks to preserve software and purchased sound libraries. Signature counts change; check the original page.

Administration does not establish completed liquidation. A sale, licensing agreement, authorized archive or transfer of software stewardship remains possible, but none is confirmed. Contact administrators and public developer channels respectfully, asking for: preservation of server assets and installers; continued access for existing customers; authorized offline operation; release of protocol documentation; and source release or community stewardship where third-party rights permit. No current individual ROLI employee support availability is verified.

## Android: install the original NOISE APK

### Original releases

| Release | Archive |
| --- | --- |
| 3.0.5 beta (recommended starting point) | [APKMirror](https://www.apkmirror.com/apk/roli/noise/noise-3-0-5-release/noise-3-0-5-android-apk-download/) |
| 2.5.1 beta | [APKMirror](https://www.apkmirror.com/apk/roli/noise/noise-2-5-1-release/noise-2-5-1-android-apk-download/) |
| 2.2.11 beta | [APKMirror](https://www.apkmirror.com/apk/roli/noise/noise-unreleased-2-2-11-release/noise-unreleased-2-2-11-android-apk-download/) |
| Other archived releases | [APKMirror catalogue](https://www.apkmirror.com/apk/roli/noise/) |
| Alternative archive | [APKPure](https://apkpure.net/ru/noise/com.roli.noise/download) (verify version, packaging and signature before use) |

APKMirror identifies 3.0.5 as package `com.roli.noise`, version code 16, ARM64-v8a, minimum and target Android API 23, signed by ROLI. The archive is approximately 66 MB. Older versions are useful for comparing behavior and resource formats. The original Android beta was intended for a limited range of devices; installation is not proof of full compatibility.

Prefer unmodified APKs with the original signature. Record SHA-256 and signer certificate for each acquired binary. Do not download unknown modified APKs or overwrite a functioning historical installation.

### Why normal installation fails

Android 15 blocks new installs targeting API levels below 24. NOISE targets API 23. Android 14 blocks apps targeting below API 23, so this particular version may install normally there; OEM-specific restrictions and other compatibility problems can still apply.

- [Android 15 behavior changes — minimum target SDK](https://developer.android.com/about/versions/15/behavior-changes-all#minimum-target-api-level)
- [Android 14 behavior changes](https://developer.android.com/about/versions/14/behavior-changes-all)

### Method A: Shizuku + Install with Options (no PC or root required)

1. Download [Shizuku](https://github.com/RikkaApps/Shizuku/releases/latest) and [Install with Options](https://github.com/zacharee/InstallWithOptions/releases/latest) from their official release pages.
2. Enable Android Developer options (tap Build number / OS version repeatedly under About phone; menu names vary).
3. Enable Wireless debugging on Android 11+ and pair Shizuku using its in-app instructions. Start the service and confirm it is running. See the [Shizuku setup guide](https://shizuku.rikka.app/guide/setup/).
4. On Xiaomi / Redmi / POCO, check the additional settings listed below before attempting installation.
5. Download the original NOISE 3.0.5 APK from APKMirror.
6. Open Install with Options and authorize it to use Shizuku. Grant any required file access or installation permission.
7. Tap **Choose Files**, then select the downloaded APK.
8. Enable **Bypass Low Target SDK Block**. Leave unrelated flags at their defaults; disabling verification is not necessary.
9. Tap **Install** and accept any vendor confirmation dialog.
10. Launch NOISE. Record the app version, Android version, device model, whether the onboarding completes, and whether the base sound bundle downloads.

**Observed result:** the project initiator successfully installed NOISE on Redmi Note 12S, but the first-run sound bundle remains unavailable. This workaround fixes installation, not discontinued online content delivery.

#### Xiaomi / Redmi / POCO: INSTALL_FAILED_USER_RESTRICTED

The project initiator encountered:

```text
com.roli.noise
INSTALL_FAILED_USER_RESTRICTED:
Install canceled by user
```

This error is distinct from the low target SDK restriction. Xiaomi's vendor restrictions can block shell-based installation even when Shizuku is running and installation from unknown sources is allowed.

Go to **Settings → Additional settings → Developer options** and check:

- **USB debugging**
- **Install via USB** (especially important)
- **USB debugging (Security settings)** (separate from ordinary USB debugging)

The settings may also be required when using wireless debugging. Depending on the OS version, a Xiaomi account, SIM card, network access or additional confirmation may be required; these are possible OEM requirements rather than universal steps. Restart Shizuku if necessary and retry with only the target SDK workaround enabled.

If the device is managed by an employer or a restricted user/profile, use an authorized unrestricted personal device rather than attempting to defeat its administrator's policy.

- [Install with Options — troubleshooting and source code](https://github.com/zacharee/InstallWithOptions)
- [Shizuku — MIUI-specific instructions](https://shizuku.rikka.app/guide/setup/)

### Method B: ADB from a computer

Install [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools), enable USB debugging, connect and authorize the device. Rename the downloaded APK to `noise.apk` or use its actual filename.

```sh
adb devices
adb install --bypass-low-target-sdk-block noise.apk
```

If an installation already contains soundpacks, **do not uninstall it or clear its data** to resolve a version/signature conflict. Preserve it first. Other possible failures include ABI incompatibility, insufficient storage and incomplete split APKs.

### Safety and diagnostics

Legacy software may have unpatched vulnerabilities. Use a spare device or isolated test environment, avoid entering sensitive account credentials, retain normal security checks, and turn off debugging or revoke unnecessary permissions after testing.

Useful read-only diagnostics:

```sh
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.sdk
adb shell getprop ro.product.cpu.abilist
adb shell dumpsys package com.roli.noise
adb logcat -d
```

For an archived APK, use Android SDK `apksigner verify --print-certs noise.apk` and a local SHA-256 utility (on PowerShell: `Get-FileHash .\noise.apk -Algorithm SHA256`). Never publish raw logs containing personal data, tokens or receipts.

## Connect and play without NOISE

### Within NOISE

If onboarding allows access to the app, turn on Bluetooth and the necessary permissions (on older Android apps, location permission and location services can be needed for BLE scanning). Power on the Seaboard Block and look for **Connect BLOCKS** in NOISE settings. Other connected magnetic modules may appear via the same topology; test and document this rather than assuming every configuration works.

ROLI devices use Bluetooth Low Energy MIDI (BLE MIDI), not Bluetooth audio. Conventional Bluetooth settings alone may not establish the MIDI connection.

### Android alternatives

- [MIDI BLE Connect](https://play.google.com/store/apps/details?id=com.mobileer.example.midibtlepairing): discover and connect the BLOCKS device through Android's MIDI service; grant requested permissions.
- [DRC Polyphonic Synthesizer](https://play.google.com/store/apps/details?id=com.imaginando.drc): check current MIDI/MPE support, select the connected device if available, choose an expressive preset and test.
- [Expressive MIDI Synthesizer — candidate](https://play.google.com/store/apps/details?id=com.mpesynth.app): previously identified alternative; listing and exact feature support need verification.

Try BLE MIDI Connect → scan/select Seaboard → open the synth → select MIDI input and appropriate MPE mode/preset. If BLE fails, use a data-capable USB cable with USB host/OTG support, where supported by the device and app.

### iOS and desktop alternatives

- [GarageBand](https://apps.apple.com/app/garageband/id408709785): in song settings, look under Advanced → Bluetooth MIDI Devices and connect the Seaboard. Basic MIDI playback is useful; full MPE support varies by app/instrument.
- [Animoog Z](https://apps.apple.com/app/animoog-z-synthesizer/id1586841361): expressive synth candidate; check MPE configuration.
- [Surge XT](https://surge-synthesizer.github.io/): free desktop MPE synth.
- [ROLI MPE resources](https://roli.com/mpe).

These are interim ways to play music, not substitutes for NOISE's sound library, grooves or BLOCKS-specific workflow. None of the alternative mobile combinations has been validated on the project initiator's device yet.

## Preserve mobile soundpacks

**Highest priority: recover the initial sound bundle and document local asset formats.**

The app itself survives, but the base sound bundle may be essential to reach its playable interface. Preserve working installations before attempting modifications.

### Potential sources

1. Existing Android or iOS devices with NOISE installed and sounds already downloaded.
2. Owner-controlled historical backups, app data archives, old iTunes libraries or iMazing exports.
3. ROLI Vault and community-maintained inventories.
4. Previously purchased desktop soundpacks via ROLI Connect / ROLI Studio.
5. Original publisher or rights holders willing to release preservation assets.

A [historical community report](https://www.reddit.com/r/ROLI/comments/xnhrr1/) says that purchases made in NOISE appeared in ROLI Connect after registering ROLI Studio. Another [2024 discussion](https://www.reddit.com/r/ROLI/comments/1fhizgu/free_the_music_are_you_sure/) may help clarify the relationship between NOISE and ROLI Studio. This is a lead, not a promise that entitlements can currently be restored or that every pack is available.

### Desktop paths to investigate

- [ROLI Connect download lead](https://roli.com/us/static/download-roli-connect)
- [Official ROLI software file locations](https://support.roli.com/en/support/solutions/articles/36000389148-useful-file-locations)
- Windows download cache candidate: `%AppData%\ROLI\ROLI Connect\Downloads\` (community lead, may vary by version)
- Windows soundpacks: `C:\Users\Public\Documents\ROLI\Soundpacks\` (may be shown as Public Documents in Explorer)
- Mac: consult the official file locations page for version-specific paths.

Community reports describe some `.rpkg` packages as ZIP-like archives with metadata. Verify this against an actual locally owned sample before treating it as a format specification.

**Mobile and desktop packs are not automatically interchangeable.** The original NOISE used different sound engines; for example, ROLI's [NOISE / Equator preset compatibility article](https://support.roli.com/en/support/solutions/articles/36000051125-are-noise-and-equator-presets-transferable-) documents SWAM-based sounds from Audio Modeling. Separate engine compatibility, assets, presets, grooves, licensing and catalog metadata.

### Inventory schema

Create a metadata-only public registry. Each entry should contain:

| Field | Description |
| --- | --- |
| Pack identifier | Stable original ID if known |
| Display name / version | Original name and version |
| Platform and app version | Android / iOS / desktop, tested version |
| Asset format / engine | Observed container and sound engine |
| Size and SHA-256 | Integrity and duplicate detection |
| Base / optional | Required starter bundle or optional pack |
| Availability | Missing / known to exist / owner-preserved / authorized distribution |
| Source and confidence | Public reference or anonymized owner report |
| Compatibility | Verified results per client |
| Rights | Redistribution permission and known restrictions |

Do not include personal receipts, login data, private backups or proprietary binary assets in the public registry.

### Preservation steps for existing devices

- Do not clear app data, uninstall, factory reset, update the app or sign out before preservation.
- If NOISE currently works offline, initially keep the device offline while documenting and backing it up.
- Record app version, firmware, device OS, available pack names, installed storage size, offline behavior and screenshots.
- Make a local owner-controlled backup before experimenting; document which files the platform actually includes.
- Identify app-private storage, external app-specific storage, caches and download manifests. Android's app sandbox may prevent direct access; use supported backup/export mechanisms or a research device with appropriate authorized access.
- Record hashes and keep originals read-only. Work on copies, never the sole working installation.
- Preserve user-created projects and grooves separately where possible.

## iOS: recover the original app

| Field | Research lead |
| --- | --- |
| App name | NOISE — Music Made Mobile |
| App Store ID | 1011132019 |
| Last archived version | 3.3.1 |
| Reported release date | 2018-04-30 |
| Reported size / minimum OS | ~134 MB / iOS 9.3 |
| Verified downloadable IPA | Not found |

Version metadata is from an earlier third-party archive lead; confirm against an actual copy.

- [Original App Store URL](https://apps.apple.com/us/app/noise/id1011132019)
- [App metadata archive](https://appshunter.io/ios/app/noise/id1011132019)
- [Active IPA search / replacement development thread](https://www.reddit.com/r/ROLI/comments/1xc4kcn/any_chance_someone_has_an_ios_ipa_file_for_noise/)
- [Legacy Store](https://legacystore.app/) and [Decrypt.day](https://decrypt.day/) are previously searched catalogue leads, **not confirmed sources of NOISE**. Avoid untrusted binaries and respect distribution rights.

### Recovery A: previous App Store acquisition

Use the Apple Account that originally acquired NOISE. Check App Store → account/profile → Apps / Purchased → My Apps → Not on this iPhone. Search the acquired-app library, not just the general App Store search. Check hidden purchases and your purchase history if relevant. If Apple has withdrawn the binary from redownload, a purchase receipt does not guarantee retrieval.

### Recovery B: iMazing

1. Download [iMazing](https://imazing.com/download) and connect an authorized iOS device to Windows or macOS.
2. Open Manage Apps / Library and sign in with the account that acquired NOISE.
3. Search for NOISE; try downloading a previously acquired copy and export the IPA if available.
4. Make a separate app-data backup of a device with a working installation.
5. If missing from the library, review the [community iMazing removed-app recovery procedure](https://gist.github.com/minif/473310d7c556caadf4f2ed2d97389574), which describes a historical Apps.plist / App Store ID method for previously acquired apps. Back up the plist before any changes and follow only steps appropriate to your own account.
6. Record exact errors (including HTTP 403/503), version of iMazing and OS. Store APIs and tooling change; a failure can be temporary or reflect permanent unavailability. Check current release notes before concluding that recovery is impossible.

Official guides: [App management and IPA downloads](https://imazing.com/guides/how-to-manage-apps-without-itunes), [app data backup and export](https://imazing.com/guides/how-to-export-backup-and-transfer-ios-apps-data-and-settings).

### Recovery C: IPATool

[IPATool source and documentation](https://github.com/majd/ipatool) · [Releases](https://github.com/majd/ipatool/releases/latest)

For a previously acquired app, check the installed version's help and authenticate using your own Apple Account:

```sh
ipatool auth login --help
ipatool auth login
ipatool download --help
ipatool download --app-id 1011132019
```

Flags and interactive authentication requirements vary by version; follow current upstream documentation. This is an untested recovery route for NOISE, not a confirmed download. Do not publish credentials or session tokens.

### Recovery D: existing iPhones and backups

- Disable Offload Unused Apps; do not delete or update the original NOISE installation.
- Make an encrypted local backup and export app data where supported.
- Check old iTunes Media/Mobile Applications folders and iMazing libraries for historical IPAs.
- A normal iOS backup may omit the executable and downloaded assets. Distinguish an app-data archive from an installable IPA.
- Original App Store IPAs may be encrypted and tied to account authorization. An IPA retrieved from Apple is not automatically compatible with [AltStore](https://altstore.io/); use supported account-authorized installation where possible.
- Ask the owners in the IPA search thread to report app version, pack inventory and preservation options. Do not ask for their credentials or unauthorized redistribution.

## Technical research

### Track A — application inventory and Android modernization

Preserve original version identifiers, hashes, certificates and supported ABIs. Inspect manifest, Java/Kotlin entry points, packaged resources, native C/C++ libraries, JNI interfaces, network dependencies and audio engine boundaries. Compare 2.2.11, 2.5.1 and 3.0.5 where available.

Questions to answer:

- Which component triggers the starter-bundle download?
- Does the application support offline startup if all local assets exist?
- Which files, manifests, indexes and integrity checks are required for a valid local library?
- Which data is stored in app-private, external or cached locations?
- Which code depends on Google Play billing, account login, project sync or remote configuration?
- Which Android versions and ABIs can run the native audio engine reliably?
- How do Bluetooth permissions, scoped storage, audio focus, background lifecycle, display scaling and recent Android compatibility requirements affect functionality?

Do not assume the original native engine can be rebuilt without source. A lawful compatibility layer, upstream source release or independent implementation may be necessary.

### Track B — backend and network research

Historical service leads from earlier research:

| Host | Reported role | Confidence |
| --- | --- | --- |
| `noise.fm` | NOISE project/community service | Historical lead; API paths and current availability unknown |
| `auth.roli.com` | ROLI account authentication | Historical lead; actual NOISE integration unknown |
| Other content / CDN endpoints | Initial bundle and optional soundpack delivery | Unknown; discover through authorized analysis |

Document actual observed requests and errors with owned test devices and controlled infrastructure. Record endpoint purpose, HTTP method, schema, dependencies, timestamps and evidence. Redact bearer tokens, account identifiers and purchase data. Use synthetic fixtures for testing. Do not impersonate ROLI, intercept third-party sessions, collect Apple/Google/ROLI credentials or fabricate purchase entitlements.

First determine whether local asset import alone solves startup. A full replacement backend may be unnecessary.

### Research toolchain

| Tool | Purpose |
| --- | --- |
| [JADX](https://github.com/skylot/jadx) | Inspect Android managed code |
| [Apktool](https://github.com/iBotPeaches/Apktool) | Examine manifest and resources |
| [Ghidra](https://github.com/NationalSecurityAgency/ghidra) | Inspect native code and formats within applicable rights |
| [Frida](https://github.com/frida/frida) | Observe owned test applications in controlled environments |
| [mitmproxy](https://github.com/mitmproxy/mitmproxy) | Authorized network diagnostics in a local test environment |
| [ADB / Platform-Tools](https://developer.android.com/tools/releases/platform-tools) | Install, inspect device state and collect diagnostic logs |
| [Android Studio](https://developer.android.com/studio) | Android SDK, development and emulator testing |
| [Android MIDI documentation](https://developer.android.com/reference/android/media/midi/package-summary) | Native MIDI and BLE MIDI integration |
| [JUCE](https://github.com/juce-framework/JUCE) | Candidate cross-platform audio/MIDI framework; review license before use |
| [MIDI Association](https://midi.org/) | MIDI and MPE standards |

## Proposed backend and offline architecture

This is a design proposal, **not an implemented service**.

```mermaid
flowchart TD
    H[Seaboard / Lightpad / Control Blocks] -->|USB or BLE MIDI| C[Mobile client]
    C --> E[Local audio engine and groove / loop sequencer]
    C --> L[Local library and project store]
    L --> I[Authorized asset import and validation]
    C -. Optional .-> B[Self-hosted compatible API]
    B --> A[Local profiles / authentication]
    B --> K[Catalog and metadata]
    B --> S[User-owned asset storage]
    B --> P[Optional project synchronization]
```

### Principles

- **Offline first:** core playback, expressive performance, grooves, recording and project saving must work with no external server.
- **Local import first:** a user can restore authorized assets from a local archive. Avoid recreating cloud services unless required.
- **Optional self-hosted service:** Docker Compose, persistent database and filesystem/object storage (e.g. S3-compatible MinIO if needed); no compulsory central account.
- **Independent identities:** new local accounts, not copied vendor credentials; licensed content is imported with the appropriate rights.
- **Documented formats:** catalog and manifests, versioning, checksums, provenance, backup/restore and export.
- **Compatibility:** any original-client integration must follow verified protocol research and lawful authorization. A new client should target modern Android and iOS APIs.
- **No single point of failure:** public source, build instructions, reproducible tests, versioned documentation and local copies of authorized assets.

### Proposed minimal milestones

1. Obtain an authorized starter bundle and a known-good working installation for comparison.
2. Document its structure, validate it and reproduce offline playback.
3. Import an authorized optional soundpack and reproduce its intended sound.
4. Only if needed, implement the smallest compatible local catalog/delivery interface, using synthetic test data first.
5. Add project backup/restore and optional sync, then expand to a clean-room mobile client if the original app cannot be maintained.

## Related open-source projects

| Project | Relevance and limitations |
| --- | --- |
| [GRAB](https://github.com/demixme/GRAB) · [Releases](https://github.com/demixme/GRAB/releases/latest) | Independent ROLI configuration over MIDI SysEx; supports several expressive keyboards including Seaboard Block. Lightpad and Control Blocks' per-mode configuration is outside current scope according to upstream. Not a synthesizer or NOISE clone. |
| [ROLI BLOCKS SDK](https://github.com/WeAreROLI/BLOCKS-SDK) | Original C++ BLOCKS API. Review build status and licensing. |
| [Littlefoot Examples](https://github.com/WeAreROLI/Littlefoot-Examples) | Historical BLOCKS programmable-surface examples; verify exact repository availability and supported hardware. |
| [MPE.js](https://github.com/WeAreROLI/mpejs) | Archived JavaScript MPE library; useful for web prototypes and protocol examples. |
| [Surge XT](https://github.com/surge-synthesizer/surge) | Open-source expressive synthesizer with MPE; candidate for a new independent sound engine. Not compatible with proprietary NOISE packs by default. |
| [Pi-Surge-MPE / MPE Sound Module](https://github.com/MitchSchwartz/MPE-Sound-Module) | Related standalone Raspberry Pi expressive instrument concept; verify current functionality and repository status before adopting. |
| [ROLI GitHub organization](https://github.com/WeAreROLI) | Additional official historical source repositories. |

An open-source NOISE-inspired client could combine BLE/USB MIDI, MPE, an independent synthesis engine, an expressive performance interface, pad and groove modes, a sequencer/looper and its own distributable presets. Its goal is similar usability, not a promise of identical original proprietary sounds.

### Related hardware preservation

The initial test scope covers Seaboard Block, Lightpad Block and Live / Loop / Touch-style Control Blocks. The broader ecosystem includes Seaboard Rise, Seaboard Block M, LUMI / Piano M and Piano 49. These should be tracked separately; their firmware, controls, illumination and app dependencies differ.

Preserve known-good firmware metadata and official configuration documentation. Do not flash unverified firmware or change calibration on the only working device. Standard MIDI note handling and full BLOCKS integration are different milestones.

## Roadmap

Priority: **P0** = urgent preservation / playable MVP; **P1** = compatibility and complete core workflow; **P2** = long-term expansion. Checkboxes indicate completed evidence, not intentions. Each phase has a dedicated GitHub tracking issue with the same checklist. Use [Issues](https://github.com/lgg/roli-revival/issues) to coordinate work and link evidence; keep the README snapshot in sync when tasks are completed.

### Phase 0 — community and evidence (P0)

**Tracking issue:** [#1 — Community & evidence](https://github.com/lgg/roli-revival/issues/1).

- [x] Establish public research repository and consolidated roadmap.
- [x] Identify original Android APK archives.
- [x] Demonstrate installation on one modern Android device (owner report).
- [ ] Verify Discord invitations and contact ROLI Vault.
- [ ] Contact owners and developers in the IPA and Android threads.
- [ ] Locate official documentation snapshots and archive permitted material.
- [ ] Build a version / SHA-256 / signature manifest for original binaries.
- [x] Publish a contributor-friendly compatibility report template.
- [x] Establish a public GitHub organization with preserved forks and issue trackers (organizer report; public repository inventory verified).
- [ ] Request an authorized preservation release, API documentation or source release from relevant rights holders.

### Phase 1 — original assets and offline playback (P0)

**Tracking issue:** [#2 — Soundpacks & offline playback](https://github.com/lgg/roli-revival/issues/2).

- [ ] Recover the initial mobile bundle from an authorized source.
- [ ] Locate and document the actual on-device storage layout.
- [ ] Determine required metadata, indexes, formats and engines.
- [ ] Catalogue optional soundpacks and identify missing entries.
- [ ] Investigate authorized restoration of mobile purchases via desktop accounts.
- [ ] Determine mobile / desktop pack compatibility using owned samples.
- [ ] Restore offline startup and play at least one original instrument.
- [ ] Restore an authorized optional pack, a groove and local project playback.
- [ ] Preserve copies of authorized assets with integrity checks and documented provenance.

### Phase 2 — backend interoperability (P0/P1)

**Tracking issue:** [#3 — Backend interoperability](https://github.com/lgg/roli-revival/issues/3).

- [ ] Inventory actual endpoints and their purposes.
- [ ] Distinguish essential startup dependencies from optional services.
- [ ] Document sanitized schemas and sample responses.
- [ ] Prototype local asset import and catalog with synthetic fixtures.
- [ ] If necessary, implement a minimal local compatible backend for authorized assets.
- [ ] Add local profiles, optional project sync and backup/restore.
- [ ] Provide Docker Compose, configuration and a migration guide.
- [ ] Verify offline operation with every vendor endpoint unreachable.

### Phase 3 — Android (P1)

**Tracking issue:** [#4 — Android modernization](https://github.com/lgg/roli-revival/issues/4).

- [ ] Inventory native libraries, ABI and OS support.
- [ ] Reproduce first-run failure and add diagnostics.
- [ ] Resolve modern Android SDK, permissions, storage and lifecycle requirements in a legally maintainable implementation.
- [ ] Validate BLE and USB MIDI connections and reconnection.
- [ ] Validate Strike, Press, Glide, Slide and Lift independently per note.
- [ ] Restore Lightpad modes, Control Blocks, groove/loop recording and playback.
- [ ] Validate audio latency, stability, battery behavior and background interruptions.
- [ ] Publish reproducible builds, tests and a supported-device matrix when rights permit.

### Phase 4 — iOS (P1)

**Tracking issue:** [#5 — iOS recovery](https://github.com/lgg/roli-revival/issues/5).

- [ ] Try acquired-app recovery via App Store, iMazing and IPATool.
- [ ] Locate authorized original IPA and preserved app-data archives.
- [ ] Document installation options, app signing constraints and compatible OS versions.
- [ ] Preserve base and optional asset metadata and user-created projects.
- [ ] Restore local library import and verify MPE performance on iPhone / iPad.
- [ ] Establish a maintainable, legally distributable client path.

### Phase 5 — complete expressive workflow and ecosystem (P1/P2)

**Tracking issue:** [#6 — Full expressive workflow](https://github.com/lgg/roli-revival/issues/6).

- [ ] Implement or restore instrument browsing, previews and favorites.
- [ ] Implement or restore expressive synth presets, polyphonic performance, effects and mixing.
- [ ] Implement or restore melodic patterns, drums, grooves, quantization and multitrack looping.
- [ ] Restore hardware feedback, pad illumination, topology and control mappings.
- [ ] Add independent firmware/configuration interoperability where appropriate, collaborating with GRAB.
- [ ] Evaluate clean-room mobile replacement using open-source synth and sequencer components.
- [ ] Expand beyond NOISE only after core functionality is usable.
- [ ] Document portable exports, backups, accessibility and long-term maintenance.

### Phase 6 — sustainable releases (P2)

**Tracking issue:** [#7 — Sustainable releases](https://github.com/lgg/roli-revival/issues/7).

- [ ] Publish license-reviewed source code and build instructions.
- [ ] Establish CI with unit, integration, regression and compatibility checks.
- [ ] Run physical device tests separately from automated tests.
- [ ] Publish changelog, reproducible artifacts and documented checksums.
- [ ] Maintain a vendor-independent community knowledge base.

## Testing and acceptance criteria

### Minimum viable revival

- Install and launch a supported client on a modern Android device.
- Complete onboarding without contacting discontinued vendor services.
- Import a legitimately obtained starter bundle or use a legally distributable equivalent.
- Connect Seaboard over BLE MIDI or USB and play expressive notes.
- Save and reload a local project; restart the app and reproduce playback offline.
- No forced vendor sign-in, no fake purchase receipts, no loss of preserved originals.

### Full original-workflow target

- Independently verify all five touch dimensions with overlapping notes, correct pitch bend range, MPE channels, note releases and pressure.
- Validate Lightpad note/drum modes, LED feedback and Control Blocks recording/playback controls.
- Test multiple instruments, polyphony, groove tempo, quantization, loop timing, overdubs, track mixing, persistence and exports.
- Test missing/corrupt bundles, partial imports, checksum mismatches, no network, reconnects, interrupted downloads, low storage and OS lifecycle changes.
- Record real audio latency and stability across representative devices.
- Test backward compatibility and preservation of owner data.

### Initial device matrix

| Device / platform | Installation | Launch / sound |
| --- | --- | --- |
| Redmi Note 12S | Owner-reported success using legacy-install troubleshooting | Base bundle download fails |
| Lenovo Xiaoxin Pad Pro 12.7 (Android 15) | Planned: Shizuku / ADB workaround | Untested |
| Lenovo Xiaoxin Pad 2022 | Planned: check OS version and install | Untested |
| iPhone 11 / modern iOS | IPA recovery pending | Untested |
| Historical iPhone with NOISE | Potential preservation source | Existence and data not yet confirmed |
| Android API 23–34 / 35+ reference devices | Planned compatibility tests | Untested |

Automated testing should cover every new module, including parsers with malformed inputs, local catalog, persistence, asset import, API contracts and MIDI event processing. Use synthetic or appropriately licensed fixtures. Hardware and audio performance need separate real-device validation. Do not claim complete coverage until it has been measured.

## How to contribute

Open a [GitHub issue](https://github.com/lgg/roli-revival/issues) with a clear title and one workstream: Android, iOS, bundles, backend, hardware, community, documentation or independent client.

Suggested report template:

```text
Topic:
Device and OS:
NOISE version / package identifier:
Hardware and firmware:
Installation method:
What works:
What fails:
Exact error:
Offline behavior:
Relevant public links:
Asset metadata (names, versions, hashes only):
Reproduction steps:
Evidence / remaining uncertainties:
```

Most useful contributions right now: reports from existing working NOISE installations; metadata about starter bundles and soundpack formats; reproducible installation results; leads for authorized asset recovery; verified protocol documentation; and introductions to other developers.

### Message for the community

> Hi! We are starting a community-driven ROLI Revival effort focused on preserving NOISE and the BLOCKS experience. The original Android APK can still be installed, but the initial sound bundle fails to download in our test. We want to collaborate on documenting original mobile soundpacks, restoring owner-controlled offline operation, exploring a compatible self-hosted backend, modern Android and iOS compatibility, and preserving MPE, grooves, looping and hardware integration. Are you already working on any of these areas, or do you have an existing working installation? We'd love to compare research and avoid duplicating effort. Our public roadmap is https://github.com/lgg/roli-revival.

## Preservation and licensing

This is an unofficial, independent community initiative. ROLI, NOISE, Seaboard, BLOCKS and other product names belong to their respective rights holders. No affiliation or endorsement is implied.

The original applications, sound engines, commercial soundpacks and firmware may contain proprietary or third-party intellectual property. Discontinuation, insolvency or a previous purchase does not automatically grant redistribution rights. This repository is for documentation, original code, public references, metadata and independently created or appropriately licensed test fixtures.

Do not upload proprietary binaries or paid libraries without explicit redistribution authorization. Do not upload account secrets, receipts with personal information, private device backups, or authentication tokens. Do not bypass payment or licensing to unlock content the user has not acquired. Focus on owner-controlled preservation, lawful interoperability and independently licensed alternatives. Seek permission for a public preservation release where possible.

No license for third-party material is implied. Select and document an appropriate license for newly contributed project code before code releases.

---

**Long-term goal:** a musical instrument should outlive the company that manufactured it. Preserve the original experience where possible; build sustainable, open alternatives where necessary.
