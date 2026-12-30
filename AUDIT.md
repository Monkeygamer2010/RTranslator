# RTranslator 3.0 audit: open source and privacy

| | |
|---|---|
| Audited | branch `v3.00`, commit `ae96b008e31323ba8b75f94e8b5d4c29b8c1307e` (version `3.0.0-beta2`, code 27) |
| Date | 2026-12-30 |
| Method | Source review, dependency resolution and a release APK built from this commit. **No phone, emulator or packet capture was used.** |
| Analysis | Claude (Claude Code), with two read-only subagents. Serious findings and all-clears were re-checked against the code before being written here. |
| App code changed | None. This file is the only addition. |

**Confidence labels**

- **Verified**: read in the code or binary, or reproduced by a command.
- **Likely**: the code path was traced, but it needs a run on a device to prove.
- **Could not verify**: not established. It is never a clean result.

`J/` below means `app/src/main/java/nie/translator/rtranslator/`.

## 1. Verdicts

### Is the 3.0 code fully open source? **No.** (Verified)

The app's own code is Apache-2.0, and every Gradle dependency and native library has public source. No Google Play Services, ML Kit, Firebase, ad or crash-reporting classes are in the APK. The app still falls short of "100% open source":

- The APK ships a tokenizer file licensed for **non-commercial use only** (F6).
- One of the three translation models, **HY-MT, is under a Tencent licence that is not open source** and excludes the EU, UK and South Korea (F7).
- A **prebuilt AAR is committed** instead of being built from source (F16).
- The downloaded models are open **weights**; this does not mean the training data or recipe is open.

### Is it private? **No.** (Code Verified; packets not observed)

- The ONNX Runtime library in the app **sends telemetry to Microsoft**, including the phone's `ANDROID_ID`, and the app does not turn it off (F1). No audio, transcript or translation text was found in the events it logs (Likely: read from upstream source, not captured).
- The Bluetooth link has **no encryption or authentication of its own**, and some of it works without the user's approval (F2 to F5).
- Text handed to the system text-to-speech engine may leave the phone if a network voice is used (F13, Could not verify).

The fix for F1 is small (a manifest entry and one line of code) and is the most important item here.

### README claims

| Claim | Result |
|---|---|
| Whisper-Small through ONNX Runtime | Verified that Whisper ONNX files are loaded by ONNX Runtime. That the weights are "Small" and unmodified: Could not verify. |
| NLLB replaced by Bergamot, Madlad or HY-MT | Verified that NLLB can no longer be selected. Its code, tokenizer and a user-facing mention remain (F6, F26). |
| ML Kit replaced by FastText and Lingua | Verified: no ML Kit classes in the APK. |
| "100% open source" | Not true (see above). `README.md:74` says 100%, `README.md:3` says "almost". |
| No personal data, no server, network only for downloads | **Not true** (F1). |
| System text-to-speech | Verified (`J/tools/TTS.java:45-88`). |

## 2. Findings, by severity

### Critical

#### F1. ONNX Runtime sends telemetry to Microsoft
**Confidence:** Verified that it is in the APK, starts by itself, is on by default and is not disabled. That packets actually leave a phone: Likely.

**Evidence**

- `app/build.gradle:151`: `onnxruntime-android:1.30.0`.
- The library's manifest adds `ai.onnxruntime.TelemetryInitializer`, a provider that runs at every process start. It is in the merged release manifest (`initOrder=100`).
- `libonnxruntime.so` in the built APK contains `https://mobile.events.data.microsoft.com/OneCollector/1.0`.
- The library's Java `HttpClient.calculateID` reads `Settings.Secure` `android_id` and returns `a:<id>`. It also passes device maker and model, OS version, app package and version to the native telemetry code.
- ONNX Runtime v1.30.0 [`docs/Privacy.md`](https://github.com/microsoft/onnxruntime/blob/v1.30.0/docs/Privacy.md): telemetry is **on by default** in official builds, Android included.
- v1.30.0 `onnxruntime/core/platform/posix/telemetry.cc`: a `ProcessInfo` event (OS, CPU model, core count, RAM, architecture, device class, network context) and per-model events (model file and graph names, hashes, metadata, run counts and durations, error messages after scrubbing). Sampling is 100%. ONNX Runtime blanks the app name, language and time-zone fields.
- No `setTelemetry`, `ORT_DISABLE_TELEMETRY` or manifest removal anywhere in `app/`. ONNX environments are created at `J/voice_translation/neural_networks/NeuralNetworkApi.java:58,93`, `J/voice_translation/neural_networks/translation/Translator.java:246` and `J/voice_translation/neural_networks/voice/Recognizer.java:183`.
- **When it appeared:** commit `56bcc99` (2026-10-07) moved ONNX Runtime from 1.23.2 to 1.30.0 to fix a crash. The official AARs for 1.23.2 and 1.28.0 have no telemetry provider and no collector URL; 1.29.0 and 1.30.0 do.
- Events are cached on the phone, so using the app offline only delays the upload.

**Fix** (do the first two together)

1. In `app/src/main/AndroidManifest.xml`, remove the provider:
   ```xml
   <provider android:name="ai.onnxruntime.TelemetryInitializer"
       android:authorities="${applicationId}.onnxruntime_telemetry_initializer"
       tools:node="remove" />
   ```
2. In `Global.attachBaseContext`, call `Os.setenv("ORT_DISABLE_TELEMETRY", "1", true)`.
3. Most thorough: build ONNX Runtime with `--no_telemetry`.

`OrtEnvironment.setTelemetry(false)` alone is **not** enough: upstream documents it as suppressing only non-essential events. Confirm any fix with the capture in section 9.

### High

#### F2. Bluetooth conversations are not encrypted or authenticated by the app
**Confidence:** Verified (code). That a nearby sniffer can read them: Likely.

**Evidence:** all GATT characteristics use plain `PERMISSION_READ` / `PERMISSION_WRITE` (`J/bluetooth/BluetoothConnectionServer.java:490-505`). There is no `createBond`, cipher or key agreement in `J/bluetooth/` or the conversation classes. Conversation text, language, `ANDROID_ID` and profile photo are sent as they are (`J/voice_translation/_conversation_mode/communication/ConversationBluetoothCommunicator.java:348-365`). If two phones happen to be paired in system settings, Android may encrypt the link, but the app never requires it.

**Fix:** require encrypted, MITM-protected characteristics with bonding, or add an authenticated key exchange with a code both users compare.

#### F3. A device the user never approved can fetch the profile photo
**Confidence:** Likely (whole path read; not run).

**Evidence:** any GATT client that connects gets a channel (`J/bluetooth/BluetoothConnectionServer.java:94`). The data and name-update write handlers (`:302`, `:366`) and the read handler (`:387`) never check that the peer was approved. Incoming data only needs a non-empty name (`J/bluetooth/BluetoothCommunicator.java:527-529`). One header then makes the app send its photo back to that sender (`ConversationBluetoothCommunicator.java:205-208`), and the send path filters by name only (`J/bluetooth/BluetoothConnection.java:103-131`).

**Fix:** in every server read and write handler except connection request and resume, reject unless `getPeer().isConnected()`.

#### F4. An unapproved device can inject messages and edit the recent-contacts list
**Confidence:** Likely.

**Evidence:** message writes are accepted from any connected GATT device (`BluetoothConnectionServer.java:272-295`; only the name length is checked, `BluetoothCommunicator.java:521`). In Conversation mode the text is translated, shown and spoken (`J/voice_translation/_conversation_mode/_conversation/ConversationService.java:164-184`). Another header inserts a recent contact with a sender-chosen ID and name (`ConversationBluetoothCommunicator.java:164-178`).

**Fix:** the same approval gate as F3.

#### F5. A dropped connection can be taken over without any prompt
**Confidence:** Likely.

**Evidence:** reconnection is keyed on the peer's name, which is broadcast openly (`BluetoothCommunicator.java:643-646`). Server side, a new device presenting a lost peer's name is moved onto that peer's channel (`BluetoothConnectionServer.java:191-260`). Client side, an advertisement with that name triggers an automatic reconnect (`BluetoothCommunicator.java:393-394`, `BluetoothConnectionClient.java:641-661`). The window is 30 seconds (`J/bluetooth/Channel.java:36`).

**Fix:** resume only with a secret agreed when the user approved the peer.

#### F6. A non-commercial NLLB tokenizer ships in the APK and is not used
**Confidence:** Verified.

**Evidence:** `app/src/main/assets/sentencepiece_bpe.model` has SHA-256 `14bb8dfb…b555a`, the same object as `sentencepiece.bpe.model` in `facebook/nllb-200-distilled-600M`, which is tagged **CC-BY-NC-4.0**. `J/voice_translation/neural_networks/translation/Translator.java:249-252` still copies it to storage. Only the NLLB modes use it, and nothing selects them (`J/Global.java:140`, `J/LoadingActivity.java:308-338`).

**Fix:** delete the asset, those lines and the NLLB branches.

#### F7. HY-MT is not open source and comes without its licence
**Confidence:** Verified.

**Evidence:** `J/Global.java:381-393` downloads `HY-MT.zip`. The model's [licence](https://huggingface.co/tencent/HY-MT1.5-1.8B/raw/main/License.txt) does **not apply in the EU, UK or South Korea** (use there is unlicensed), restricts uses (including military), forbids using outputs to improve other AI models, and requires a copy of the licence and a Notice file with every distribution. The zip contains only model, tokenizer and config files. `app/src/main/res/values/strings.xml:214` says nothing about any of this.

**Fix:** remove HY-MT, or label it non-open, show the licence and territory limit before download, and ship the licence and notice.

### Medium

#### F8. A malformed Bluetooth write can crash the app
**Confidence:** Likely.

**Evidence:** `J/bluetooth/BluetoothMessage.java:68` parses attacker-supplied bytes with `Integer.valueOf` and nothing catches the exception (called from `BluetoothConnectionServer.java:276,306`). Similar unchecked parses: `ConversationService.java:169`, `ConversationBluetoothCommunicator.java:186`. Incoming fragment buffers have no size limit (`BluetoothConnectionServer.java:281`).

**Fix:** validate length and digits, catch per packet, cap buffers.

#### F9. Persistent identifiers go over the air
**Confidence:** Verified.

**Evidence:** `ANDROID_ID` is sent to every connected peer in cleartext (`J/Global.java:1066-1068`, `ConversationBluetoothCommunicator.java:348-355`). The advertisement carries the chosen name plus a two-character suffix that never changes (`J/bluetooth/tools/BluetoothTools.java:175-187`), at high transmit power (`BluetoothCommunicator.java:637-646`), so a user can be followed despite Bluetooth address rotation.

**Fix:** use a random per-install or per-session ID and rotate the suffix.

#### F10. A peer is identified only by its name
**Confidence:** Verified.

**Evidence:** the approval prompt shows just the name (`J/voice_translation/_conversation_mode/PairingFragment.java:112-130`), and a saved contact photo is attached by name (`ConversationBluetoothCommunicator.java:82-93`), so a copied name looks like a known friend. New incoming connections do require a tap.

**Fix:** tie saved contacts to a key, and show a verification code.

#### F11. Conversation text is written to the system log in release builds
**Confidence:** Verified. `minifyEnabled false` (`app/build.gradle:75,82`), so nothing strips these.

**Evidence:**

- Bluetooth text in and out: `J/bluetooth/Channel.java:111,122`; `BluetoothConnectionServer.java:291,321`; `BluetoothConnectionClient.java:286,340`.
- Translation input and output: `Translator.java:653,727,855,1366,1372` (`LOG = true` at `:74`).
- Transcripts: `J/voice_translation/neural_networks/voice/Recognizer.java:516,544-545`.
- Skipped text: `J/voice_translation/_walkie_talkie_mode/_walkie_talkie/WalkieTalkieService.java:493`.

Readable through adb, bug reports and privileged apps, not by ordinary apps.

**Fix:** remove these, or log only when `BuildConfig.DEBUG`.

#### F12. Downloads are not verified by checksum or signature
**Confidence:** Verified.

**Evidence:** the "integrity test" only checks that ONNX Runtime can load a model (`J/downloader/Downloader.java:278-345`). Mozilla, Tatoeba and dictionary downloads skip it (`J/Global.java:351-362, 415, 550`). `public_key.pem` at the repo root is used by no code. An upgrade from 2.0 marks files as tested without testing them (`J/LoadingActivity.java:147`). Transport is HTTPS and files land in private storage, so the risk is a replaced release asset or a compromised account.

**Fix:** embed a SHA-256 per file and check it before use.

#### F13. Text-to-speech may use a network voice
**Confidence:** Verified that nothing excludes network voices. Whether text leaves: Could not verify. Details in section 7.

**Evidence:** `J/tools/TTS.java:45-88` uses the system default engine; voices are filtered by quality only (`:215-226`). No use of `isNetworkConnectionRequired`.

**Fix:** pick only voices that need no network, and say so in the UI.

#### F14. The privacy policy and README do not match the app
**Confidence:** Verified.

**Evidence:** `privacy/Privacy_Policy_en.md:11,34,46` says audio and transcripts go to Google (true of an older version, not this code). `README.md:132` says no personal data is collected (not true, F1). The in-app consent box links the **v2.00** policy (`app/src/main/res/values/strings.xml:109`).

**Fix:** write a 3.0 policy and link it.

#### F15. Downloaded dictionary data has no licence or attribution
**Confidence:** Verified for zip contents and the builder script; Likely that the released database came from that script.

**Evidence:** `J/Global.java:410-423` (`Tatoeba.zip`) and `:550-551` (`TranslationDictionaries.zip`) each contain only a `.db` file. The [builder](https://github.com/niedev/OnnxModelsEnhancer/tree/main/TranslationDictionariesBuilder) merges Wiktionary (CC BY-SA / GFDL), Apertium (GPL) and FreeDict (per-dictionary, mostly GPL; not checked one by one). Tatoeba is CC BY 2.0 FR. None is credited in the app or README.

**Fix:** ship attribution and licence files and add a notices screen.

#### F16. `sqlite4java` is a committed prebuilt binary
**Confidence:** Verified for where it was built; whether it matches public source: Could not verify.

**Evidence:** `app/libs/sqlite4java-android-release.aar` (`app/build.gradle:155`). Source is public at `niedev/sqlite4java`, but the `.so` files carry paths from a developer's Windows machine and were built with NDK r25. It bundles SQLite 3.46.0 (`app/src/main/cpp/src/libs/sqlite4java/include/sqlite3.h`), older than the fixes for CVE-2025-6965 and CVE-2025-29087 (reachability not assessed).

**Fix:** build it from source as a submodule with a current SQLite.

#### F17. The build's inputs are not pinned or verified
**Confidence:** Verified.

**Evidence:**

- PCRE2 10.39 is downloaded during the native build with **no hash**: `ssplit-cpp/cmake/FindPCRE2.cmake:13,27,76` in the Bergamot submodule. 10.39 predates the fix for CVE-2022-1586 (reachability not assessed).
- No Gradle dependency verification or lockfiles.
- JitPack is allowed for every group (`build.gradle:7,22`). PRDownloader, silero VAD and RadioGroupPlus come only from there (`app/build.gradle:128,130,142`).
- `gradle/wrapper/gradle-wrapper.properties` has no `distributionSha256Sum`. The wrapper jar matches the official checksum for the old Gradle 4.6.

**Fix:** add dependency verification, restrict JitPack with a content filter, hash and update PCRE2, set the distribution checksum.

### Low

| ID | Finding and evidence | Confidence | Fix |
|---|---|---|---|
| F18 | `VoiceTranslation`, `Settings`, `Access` and `Image` activities are exported without need (`app/src/main/AndroidManifest.xml:79-95`). Another app can open WalkieTalkie mode, which uses the mic, with the `start_mode` extra (`J/voice_translation/VoiceTranslationActivity.java:153-161`). The app comes to the front, so it is visible. | Verified | `exported="false"` |
| F19 | Zip path traversal: `J/downloader/Downloader.java:411` builds a path from the zip entry name unchecked. Android 14+ is expected to reject such entries for this target SDK, so an S25+ is probably safe; Android 9 to 13 is not. Needs a malicious zip (F12). | Verified code; platform behaviour Likely | Check the canonical path |
| F20 | The full picked photo stays in `cache/temporary_images/` (`J/tools/GalleryImageSelector.java:213`), even after the avatar is removed, and may keep EXIF location. | Verified | Delete after cropping |
| F21 | DJL's tokenizer calls a "call home" routine (`ai.djl` `Ec2Utils`, reached from `Tokenizer.java:48`). It first probes an `http://` cloud address that Android's cleartext block should stop. | Code Verified; that nothing is sent: Likely | Set system property `OPT_OUT_TRACKING=true` |
| F22 | Unused or old libraries: `nimbus-jose-jwt:5.1` (`app/build.gradle:154`, no references; pulls `json-smart` 2.3, CVE-2023-1370), `work-runtime` (`:144`, no references; adds boot permission and components), native protobuf 3.14.0 (older than the fix for CVE-2021-22570). Reachability not assessed. | Verified | Remove or update |
| F23 | No third-party notices or in-app licence screen. `NOTICE.txt:1-2` is Apache Software Foundation boilerplate that does not describe this project. `README.md:143-155` still lists ML Kit and NLLB. | Verified | Generate notices |
| F24 | The APK carries Google's encrypted dependency-metadata block (signing block `0x504b4453`); `app/build.gradle:26` has no `dependenciesInfo` setting. F-Droid treats this as non-free. | Verified | `dependenciesInfo { includeInApk = false }` |
| F25 | Generated protobuf code is committed without its `.proto` (`app/src/main/cpp/src/protobuf/dictionary_data.pb.cc`, `J/databases/tatoeba/LinksData.java`). The `.proto` files are in `niedev/OnnxModelsEnhancer`. | Verified | Commit them |
| F26 | Leftovers: see section 8. | Verified | Remove |
| F27 | The text box allows keyboard learning (`app/src/main/res/layout/fragment_translation.xml:277`); copied text is not marked sensitive (`J/voice_translation/_text_translation/TranslationFragment.java:332,343`). | Verified | `IME_FLAG_NO_PERSONALIZED_LEARNING`; sensitive clip flag |
| F28 | Requester names and times are appended to `sdcard/log.txt` (`J/tools/FileLog.java:29-45`, called from `PairingFragment.java:116`). Without storage permission the write should fail. Saved contacts are kept until deleted by hand. | Code Verified; write fails: Likely | Remove `FileLog`; offer expiry |
| F29 | The release build is signed with the debug key (`app/build.gradle:94`). | Verified | Use a release key |

### Info

- Declared but apparently unused permissions: `SEND_DOWNLOAD_COMPLETED_INTENTS`, `BROADCAST_STICKY` (`app/src/main/AndroidManifest.xml:17-18`). (Likely)
- The APK includes unused desktop binaries from `jna-5.14.0.jar` (Windows, macOS, AIX). (Verified)
- Cropping a profile photo hands it to an external crop app (`J/tools/GalleryImageSelector.java:216-236`). (Verified)
- The emoji compatibility initializer may ask Google's font provider on the phone for a font; no app content is involved. (Likely)

## 3. Checked and found fine

| Check | Evidence | Confidence |
|---|---|---|
| No Play Services, ML Kit, Firebase, Crashlytics, ad SDK or other crash SDK | All 37,897 class names in the built APK searched. The only telemetry-named classes are ONNX Runtime's (F1). Does not rule out renamed or native code. | Verified |
| Backups and device transfer carry no app data | `allowBackup=false` (`app/src/main/AndroidManifest.xml:51`); `app/src/main/res/xml/data_extraction_rules.xml` excludes every domain | Verified |
| Cleartext traffic is off | No `usesCleartextTraffic` or network security config; target SDK 36 | Verified |
| App's own download URLs are HTTPS | `J/Global.java:351-551` | Verified |
| No WebView, raw socket or other HTTP client in app code | Search of `J/`. Downloads go through PRDownloader (`J/downloader/Downloader.java:171`). | Verified |
| Native libraries import no socket functions | Undefined symbols of all arm64 `.so` files in the APK. ONNX Runtime uploads through Java. Bergamot imports `popen` (use not traced). | Verified for dynamic imports |
| No Android speech recognition service is used | Search of `J/`; recognition is Whisper on the phone | Verified |
| Audio and conversation text are not written to files by app code | `J/voice_translation/VoiceTranslationService.java`; the only database table is recent contacts. Logs are F11. | Verified |
| `FileProvider` is private and narrow | Not exported; only `cache/temporary_images/` (`app/src/main/res/xml/filepaths.xml`) | Verified |
| Downloaded models cannot be swapped by other apps | Private `filesDir`; external-storage flag is `false` (`J/Global.java:79`) | Verified |
| No dynamic dependency versions | `build.gradle`, `app/build.gradle` | Verified |
| FastText and Silero files are the official ones | Hashes equal `lid.176.ftz` and silero-vad `v4.0` | Verified |
| Bergamot Italian pack model files match Mozilla's registry | 2 of 2 model `.bin` files in `Mozilla_it.zip` are Mozilla "Release" hashes. Vocabulary and lexicon files have no registry hash; other languages not re-checked. | Verified (Italian only) |

## 4. Network endpoints (check 4)

`A` = `https://github.com/niedev/OnnxModelsEnhancer/releases/download/v1.0.0-beta/`, `B` = `https://github.com/niedev/RTranslator/releases/download/2.0.0/`

| Endpoint | Where in code | When | What is sent | HTTPS | Integrity check |
|---|---|---|---|---|---|
| `mobile.events.data.microsoft.com/OneCollector/1.0` | inside `libonnxruntime.so` | From app start, batched | `ANDROID_ID`, device and app info, model and performance events | Yes | n/a |
| `B` + 6 `Whisper_*.onnx` | `J/Global.java:464-545` | First setup | IP, User-Agent, byte range | Yes | Load test only |
| `A` + `TranslationDictionaries.zip` | `J/Global.java:550-551` | First setup | Same | Yes | None |
| `A` + `Mozilla_<lang>.zip` | `J/Global.java:351-362` | A language is chosen | Same (the URL shows the language) | Yes | None |
| `A` + `HY-MT.zip`, `Madlad.zip` | `J/Global.java:381-408` | Chosen in model manager | Same | Yes | Load test only |
| `A` + `Tatoeba.zip` | `J/Global.java:410-423` | Enabled by user | Same | Yes | None |
| `B` + `NLLB_*.onnx` | `J/Global.java:425-463` | Never downloaded; list used to delete old files | Nothing | n/a | n/a |
| GitHub redirect target (`release-assets.githubusercontent.com`) | followed by PRDownloader | Each download | Same | Yes (seen from the build machine) | n/a |
| `play.google.com` TTS page | `J/GeneralActivity.java:60-62` | User taps OK in the dialog | Opens Play Store | Yes | n/a |
| Policy, project and model links | `app/src/main/res/values/strings.xml:109,203,208` | User taps | Normal browsing | Yes | n/a |
| `169.254.169.254`, `djl-telemetry-*.s3.*.amazonaws.com` | `ai.djl` library (F21) | HY-MT tokenizer load | Likely nothing | First hop no | n/a |

PRDownloader is set up at `J/downloader/DownloaderService.java:56-59`.

## 5. Manifest (check 5), merged release manifest

| Permission | Why |
|---|---|
| `INTERNET`, `ACCESS_NETWORK_STATE` | Downloads; also requested by ONNX Runtime for telemetry, DJL and WorkManager |
| `RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS` | Speech input and audio routing |
| `POST_NOTIFICATIONS`, `FOREGROUND_SERVICE`, `_MICROPHONE`, `_DATA_SYNC` | Running services and downloads |
| `BLUETOOTH_SCAN` (never for location), `_ADVERTISE`, `_CONNECT` | Conversation mode |
| `BLUETOOTH`, `BLUETOOTH_ADMIN`, `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION` (all `maxSdkVersion=30`) | Old-Android Bluetooth scanning; not granted on an S25+ |
| `WAKE_LOCK` | Keep running while working |
| `RECEIVE_BOOT_COMPLETED` | Added by the unused WorkManager (F22) |
| `SEND_DOWNLOAD_COMPLETED_INTENTS`, `BROADCAST_STICKY` | No use found |

| Component | Exported | Note |
|---|---|---|
| `LoadingActivity` | Yes | Launcher; needed |
| `VoiceTranslationActivity`, `SettingsActivity`, `AccessActivity`, `ImageActivity` | Yes | Not needed (F18) |
| `WalkieTalkieWidgetProvider` | Yes | Home-screen widget |
| androidx `SystemJobService`, `DiagnosticsReceiver` | Yes | Protected by `BIND_JOB_SERVICE`, `DUMP` |
| `GeneralActivity`, `FullScreenTextActivity`, app services, `FileProvider`, ONNX Runtime provider, androidx startup, WorkManager and Room parts | No | |

Services use `dataSync|microphone` (Conversation, WalkieTalkie) and `dataSync` (downloader). `<queries>` lists only the TTS service. Backup and cleartext: section 3.

## 6. Data on the phone (check 6)

| Data | Where | Kept | Exposure |
|---|---|---|---|
| Audio | Memory only | Session | None found |
| Transcripts, translations | Memory only | Session | Logcat (F11); clipboard if copied |
| Own name, Bluetooth suffix, settings | SharedPreferences `default` | Until uninstall | Name and suffix are broadcast |
| Own photo | `files/user_image`; full copy in `cache/temporary_images/` | Until removed; copy persists (F20) | Sent to peers (F3) |
| Peers' `ANDROID_ID`, name, photo | Room database `consumption_credit_dp` (`J/voice_translation/_conversation_mode/communication/recent_peer/RecentPeersDataManager.java:36`) | Until deleted by hand | Private storage |
| Models, download state | `filesDir`, PRDownloader database | Until uninstall | None found |
| Telemetry queue | App cache (ONNX Runtime) | Until uploaded | Sent to Microsoft (F1). Exact file location: Likely. |

## 7. Bluetooth and text-to-speech (checks 7 and 8)

**Bluetooth.** A nearby stranger can see the app's service UUID and the user's chosen name plus suffix while it advertises. They can connect and send requests without pairing. Connection requests show a prompt; reconnections do not (F5). Nothing on the link is protected by the app (F2). Headset audio routing was not audited.

**Text-to-speech.** The engine receives text only, never audio:

- The translation of the other person's speech in Conversation mode (`ConversationService.java:184`).
- Both speakers' translations in WalkieTalkie mode (`WalkieTalkieService.java:328,371`).
- In Text mode, on tapping the speaker: the **typed input** (`TranslationFragment.java:663`) or the output (`:692`).
- A conversation bubble the user taps (`VoiceTranslationService.java:417-427`).

The engine is a separate app with its own permissions and privacy policy. If it is Google's (or Samsung's, on a Galaxy), it receives that text in plain form. A network voice would send it to the vendor, and a capture limited to RTranslator would **not** show it. `README.md:123` recommends Google's engine. To limit exposure, install offline voice data and check the engine's own network settings.

## 8. Leftovers (check 9)

| Leftover | Evidence | Compiled in |
|---|---|---|
| NLLB model code and language tables | `J/voice_translation/neural_networks/translation/Translator.java:197-208,1743`; `Tokenizer.java:29-39`; `app/src/main/res/raw/nllb_supported_languages*.xml`; `J/tools/nn/CacheContainerNative.java:37` | Yes, unreachable |
| NLLB download list | `J/Global.java:425-463`, used by `J/LoadingActivity.java:126` to delete old files | Yes, used for cleanup |
| NLLB tokenizer asset | F6 | Yes |
| First-run notice still says Meta's NLLB does the translation | `app/src/main/res/values/strings.xml:203`, shown by `res/layout/fragment_notice.xml:66` | Yes, **user-visible** |
| Play Services error handling (commented out), unused error code | `J/GeneralActivity.java:139-143`; `J/tools/ErrorCodes.java:32` | Constant only |
| gRPC version variable and comments | `app/build.gradle:23`; `app/proguard-rules.pro:18-26` | No |
| Sideloading guide describes importing files from `Android/data/.../files`; no import code was found | `Sideloading.md:1-17`; only `J/access/NoticeFragment.java:91` writes a Readme there | Feature missing (Likely) |
| ML Kit, Firebase | Only README mentions | No (Verified) |

## 9. Checking real traffic on a Galaxy S25+

This shows which hosts are contacted, when, and how much. It does not show encrypted contents, and it does not need root.

1. **Install the build you want to test.** If One UI's Auto Blocker stops a sideloaded APK or adb, it is under *Settings > Security and privacy*. Turn it back on afterwards.
2. **Install PCAPdroid** (open source, on F-Droid and Play). It captures through a local VPN, so turn off any other VPN.
3. In PCAPdroid, set the target app to **RTranslator** and **start capturing before the first launch** of a fresh install.
4. Let the models download, then use all three modes, including Conversation with a second phone. Speak and translate for at least 10 minutes.
5. Force-stop the app, reopen it, and wait 5 more minutes. Queued telemetry can be sent on a later run.
6. **Read the connection list:**

   | Host | Meaning |
   |---|---|
   | `github.com`, `*.githubusercontent.com` | Expected model downloads |
   | `mobile.events.data.microsoft.com` | **F1 telemetry.** Expected with this code; must disappear after the fix. |
   | `169.254.169.254`, `*.amazonaws.com` | DJL call-home; not expected |
   | Anything else | Unexplained; investigate |

7. **Offline test:** after the downloads, switch to airplane mode, use the app, then reconnect with PCAPdroid running and see what is sent.
8. **Text-to-speech:** run a second capture targeting your TTS engine app (search Settings for "Text-to-speech" to see which; on Samsung it is often `com.samsung.SMT`, otherwise `com.google.android.tts`). Tap the speaker button while offline voices are and are not installed.
9. **Logs (F11), with a computer:** `adb logcat -v time | grep -E "messageSend|MessageReceive|Translation input|result"`.
10. **Bluetooth (F2), optional:** enable *Bluetooth HCI snoop log* in Developer options, run a conversation, take `adb bugreport` and open the log in Wireshark. The snoop log is captured above the radio, so readable text in it proves nothing. Look instead for pairing or "Start Encryption" events for the other phone; none means the link was not encrypted.

**Until F1 is fixed:** a firewall such as PCAPdroid's or NetGuard can block the app's network after the models are downloaded. Cached events will be sent if the block is later removed.

## 10. What could not be verified

- **Nothing was run on a device.** F1's uploads, F3 to F5, F8 and F21 need runtime tests.
- Upstream's published APK was not inspected, only a local build of this commit.
- Maven and JitPack binaries were not rebuilt or compared with their source, and signatures were not checked.
- `sqlite4java` was not rebuilt.
- Whisper ONNX files were not hashed or compared with OpenAI's weights. Madlad and HY-MT: only zip file lists were read.
- Tatoeba and dictionary database contents were not opened. FreeDict and Leipzig (Lingua) corpus licences were not checked.
- The changes in the `sentencepiece` and `protobuf` forks were not isolated, and code vendored inside `marian-dev` was not audited file by file.
- The PCRE2 tarball hash was not checked.
- What the TTS engine and keyboard do with text.
- Bluetooth headset audio routing.

**Network blocks met during the audit**

| Blocked | Response | Left unchecked |
|---|---|---|
| `github.com/niedev/RTranslator/releases` and other `github.com` web pages (a release tag page, a repository page, a commits feed) | 403 | Release notes and published checksums; `sqlite4java` commit history, so which commit built the AAR |
| `api.github.com` user listing | 403 | Nothing further |
| `repo1.maven.org` / `repo.maven.apache.org` | 429 rate limit | Nothing: succeeded on retry |

Google Maven and Hugging Face were reachable. Direct release-asset downloads and read-only git clones of public repositories worked, and were used to check submodules, upstream ONNX Runtime source and model files.

**Build notes.** The APK was built in a throwaway copy. Submodules were fetched at their pinned commits. Marian expects a git checkout, so a placeholder repository was created in that copy. APK SHA-256: `9cbc9f5279e44f51c914c8026dc08dcdbffc96aee3ae8e30c5fbe0f2c7c601ed` (your build will differ, as it is signed with your own debug key).

## Appendix A. Models (check 3)

| Model | Delivery | License | Restrictions | Open beyond the weights? |
|---|---|---|---|---|
| Whisper Small (6 ONNX files) | Downloaded, `J/Global.java:464-545` | MIT (`openai/whisper`); Apache-2.0 on the Hugging Face card | None found | Code yes; training data no |
| Silero VAD v4 | Bundled in the silero AAR; loaded at `J/Global.java:174` | MIT | None found | Weights only |
| FastText `lid.176.ftz` | Bundled, `J/voice_translation/neural_networks/translation/LanguageDetector.java:26,45` | CC BY-SA 3.0 | Attribution, share-alike | Code yes; trained on Wikipedia, Tatoeba, SETimes |
| Lingua n-gram models | Bundled in the Lingua jar | Apache-2.0 project; built from Leipzig corpora | Corpus terms not checked | Code yes |
| MADLAD-400 3B | Downloaded, `J/Global.java:395-408` | Apache-2.0 | None found; no license file in the zip | Dataset published; training recipe not checked |
| HY-MT 1.5 1.8B | Downloaded, `J/Global.java:381-393` | Tencent HY Community License | Excludes EU, UK, South Korea; use limits (F7) | Weights only |
| Bergamot / Firefox (47 languages listed) | Downloaded, `J/Global.java:351-362` | MPL-2.0 (Mozilla translations project; no per-model license found) | None found | Training pipeline public |
| NLLB tokenizer | Bundled asset | CC-BY-NC-4.0 | Non-commercial (F6) | n/a |
| NLLB-200 models | Not downloaded; URLs still at `J/Global.java:425-463` | CC-BY-NC-4.0 | Non-commercial | Weights only |
| Tatoeba database | Downloaded | CC BY 2.0 FR | Attribution (F15) | n/a |
| Translation dictionaries | Downloaded | Mixed (F15) | Attribution, share-alike | Builder script public |

License entries for Silero, FastText, MADLAD, HY-MT and NLLB come from the publishers' pages. Bergamot and Lingua entries are **Likely**.

## Appendix B. Gradle dependencies (check 1)

From = G Google Maven, C Maven Central, J JitPack. Licenses are as declared in each POM or its parent unless marked. **No entry is closed source** by those declarations (Verified from metadata; binaries not rebuilt). Version conflicts are already resolved. The build tool itself also fetches prebuilt Google tools (such as `aapt2` and the prefab CLI), and the Android SDK, NDK r28 and CMake 3.22.1; these are not listed below.

Build files declare Google Maven, Maven Central, JitPack and `maven.google.com` (`build.gradle:4-9,19-24`). Gradle 8.12, Android Gradle plugin 8.2.2.

### Runtime: everything that ships in the APK (107)

| Dependency | Version | License | Source | From |
|---|---|---|---|---|
| `ai.djl:api` | 0.33.0 | Apache-2.0 | https://github.com/deepjavalibrary/djl | C |
| `ai.djl:bom` | 0.33.0 | Apache-2.0 | https://github.com/deepjavalibrary/djl | C |
| `ai.djl.android:core` | 0.33.0 | Apache-2.0 | https://github.com/deepjavalibrary/djl | C |
| `ai.djl.android:tokenizer-native` | 0.33.0 | Apache-2.0 | https://github.com/deepjavalibrary/djl | C |
| `ai.djl.huggingface:tokenizers` | 0.33.0 | Apache-2.0 | https://github.com/deepjavalibrary/djl | C |
| `androidx.activity:activity` | 1.5.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.annotation:annotation` | 1.3.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.annotation:annotation-experimental` | 1.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.appcompat:appcompat` | 1.5.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.appcompat:appcompat-resources` | 1.5.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.arch.core:core-common` | 2.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.arch.core:core-runtime` | 2.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.cardview:cardview` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.collection:collection` | 1.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.concurrent:concurrent-futures` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.constraintlayout:constraintlayout` | 2.0.1 | Apache-2.0 | https://android.googlesource.com/platform/tools/sherpa | G |
| `androidx.constraintlayout:constraintlayout-solver` | 2.0.1 | Apache-2.0 | https://android.googlesource.com/platform/tools/sherpa | G |
| `androidx.coordinatorlayout:coordinatorlayout` | 1.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.core:core` | 1.8.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.core:core-ktx` | 1.8.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.core:core-splashscreen` | 1.0.1 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.cursoradapter:cursoradapter` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.customview:customview` | 1.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.documentfile:documentfile` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.drawerlayout:drawerlayout` | 1.1.1 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.dynamicanimation:dynamicanimation` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.emoji2:emoji2` | 1.2.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.emoji2:emoji2-views-helper` | 1.2.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.exifinterface:exifinterface` | 1.3.7 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.fragment:fragment` | 1.3.6 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.interpolator:interpolator` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.legacy:legacy-support-core-utils` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.lifecycle:lifecycle-common` | 2.5.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.lifecycle:lifecycle-extensions` | 2.2.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.lifecycle:lifecycle-livedata` | 2.2.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.lifecycle:lifecycle-livedata-core` | 2.5.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.lifecycle:lifecycle-process` | 2.4.1 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.lifecycle:lifecycle-runtime` | 2.5.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.lifecycle:lifecycle-service` | 2.2.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.lifecycle:lifecycle-viewmodel` | 2.5.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.lifecycle:lifecycle-viewmodel-savedstate` | 2.5.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.loader:loader` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.localbroadcastmanager:localbroadcastmanager` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.preference:preference` | 1.1.0-alpha02 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.print:print` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.recyclerview:recyclerview` | 1.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.resourceinspection:resourceinspection-annotation` | 1.0.1 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.room:room-common` | 2.2.5 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.room:room-guava` | 2.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.room:room-runtime` | 2.2.5 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.room:room-rxjava2` | 2.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.savedstate:savedstate` | 1.2.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.sqlite:sqlite` | 2.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.sqlite:sqlite-framework` | 2.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.startup:startup-runtime` | 1.1.1 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.tracing:tracing` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.transition:transition` | 1.2.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.vectordrawable:vectordrawable` | 1.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.vectordrawable:vectordrawable-animated` | 1.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.versionedparcelable:versionedparcelable` | 1.1.1 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.viewpager:viewpager` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.viewpager2:viewpager2` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.work:work-runtime` | 2.7.1 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `com.github.amitshekhariitbhu:PRDownloader` | 1.0.2 | Apache-2.0 (repo) | https://github.com/amitshekhariitbhu/PRDownloader | J |
| `com.github.gkonovalov.android-vad:silero` | 2.0.10 | MIT (repo) | https://github.com/gkonovalov/android-vad | J |
| `com.github.pemistahl:lingua` | 1.2.2 | Apache-2.0 | https://github.com/pemistahl/lingua/tree/main | C |
| `com.github.stephenc.jcip:jcip-annotations` | 1.0-1 | Apache-2.0 | http://github.com/stephenc/jcip-annotations/tree/master/ | C |
| `com.github.worker8:RadioGroupPlus` | 1.0.1 | MIT (repo) | https://github.com/worker8/RadioGroupPlus | J |
| `com.google.android.material:material` | 1.9.0 | Apache-2.0 | https://github.com/material-components/material-components-android | G |
| `com.google.code.findbugs:jsr305` | 3.0.2 | Apache-2.0 | https://code.google.com/p/jsr-305/ | C |
| `com.google.code.gson:gson` | 2.14.0 | Apache-2.0 | https://github.com/google/gson/ | C |
| `com.google.errorprone:error_prone_annotations` | 2.48.0 | Apache-2.0 | https://github.com/google/error-prone | C |
| `com.google.guava:failureaccess` | 1.0.1 | Apache-2.0 | https://github.com/google/guava | C |
| `com.google.guava:guava` | 27.0.1-android | Apache-2.0 | https://github.com/google/guava | C |
| `com.google.guava:listenablefuture` | 9999.0-empty-to-avoid-conflict-with-guava | Apache-2.0 | https://github.com/google/guava | C |
| `com.google.j2objc:j2objc-annotations` | 1.1 | Apache-2.0 | https://github.com/google/j2objc/ | C |
| `com.google.protobuf:protobuf-javalite` | 4.33.5 | BSD-3-Clause | https://github.com/protocolbuffers/protobuf | C |
| `com.microsoft.onnxruntime:onnxruntime-android` | 1.30.0 | MIT License | http://github.com/microsoft/onnxruntime | C |
| `com.microsoft.onnxruntime:onnxruntime-extensions-android` | 0.13.0 | MIT License | http://github.com/microsoft/onnxruntime-extensions | C |
| `com.nimbusds:nimbus-jose-jwt` | 5.1 | Apache-2.0 | https://bitbucket.org/connect2id/nimbus-jose-jwt | C |
| `com.squareup.moshi:moshi` | 1.13.0 | Apache-2.0 | https://github.com/square/moshi/ | C |
| `com.squareup.moshi:moshi-kotlin` | 1.13.0 | Apache-2.0 | https://github.com/square/moshi/ | C |
| `com.squareup.okio:okio` | 2.10.0 | Apache-2.0 | https://github.com/square/okio/ | C |
| `commons-codec:commons-codec` | 1.17.1 | Apache-2.0 | https://github.com/apache/commons-codec | C |
| `commons-io:commons-io` | 2.16.1 | Apache-2.0 | https://gitbox.apache.org/repos/asf?p=commons-io.git | C |
| `io.reactivex.rxjava2:rxjava` | 2.0.6 | Apache-2.0 | https://github.com/ReactiveX/RxJava.git | C |
| `it.unimi.dsi:fastutil` | 8.5.8 | Apache-2.0 | https://github.com/vigna/fastutil | C |
| `net.java.dev.jna:jna` | 5.14.0 | LGPL-2.1-or-later; Apache-2.0 | https://github.com/java-native-access/jna | C |
| `net.minidev:accessors-smart` | 1.2 | Apache-2.0 | https://github.com/netplex/json-smart-v2 | C |
| `org.apache.commons:commons-compress` | 1.27.1 | Apache-2.0 | https://gitbox.apache.org/repos/asf?p=commons-compress.git | C |
| `org.bouncycastle:bcprov-jdk15to18` | 1.83 | Bouncy Castle Licence | https://github.com/bcgit/bc-java | C |
| `org.checkerframework:checker-compat-qual` | 2.5.2 | GNU General Public License, version 2 (GPL2), with the classpath exception; The MIT License | https://github.com/typetools/checker-framework.git | C |
| `org.codehaus.mojo:animal-sniffer-annotations` | 1.17 | MIT license | https://github.com/mojohaus/animal-sniffer | C |
| `org.jetbrains:annotations` | 13.0 | Apache-2.0 | https://github.com/JetBrains/intellij-community | C |
| `org.jetbrains.kotlin:kotlin-bom` | 2.2.0 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jetbrains.kotlin:kotlin-reflect` | 2.2.0 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jetbrains.kotlin:kotlin-stdlib` | 2.2.0 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jetbrains.kotlin:kotlin-stdlib-common` | 2.2.0 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jetbrains.kotlin:kotlin-stdlib-jdk7` | 2.2.0 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jetbrains.kotlin:kotlin-stdlib-jdk8` | 2.2.0 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jetbrains.kotlinx:kotlinx-coroutines-android` | 1.6.1 | Apache-2.0 | https://github.com/Kotlin/kotlinx.coroutines | C |
| `org.jetbrains.kotlinx:kotlinx-coroutines-bom` | 1.6.1 | Apache-2.0 | https://github.com/Kotlin/kotlinx.coroutines | C |
| `org.jetbrains.kotlinx:kotlinx-coroutines-core` | 1.6.1 | Apache-2.0 | https://github.com/Kotlin/kotlinx.coroutines | C |
| `org.jetbrains.kotlinx:kotlinx-coroutines-core-jvm` | 1.6.1 | Apache-2.0 | https://github.com/Kotlin/kotlinx.coroutines | C |
| `org.ow2.asm:asm` | 5.0.4 | BSD | http://svn.forge.objectweb.org/cgi-bin/viewcvs.cgi/asm/trunk/ | C |
| `org.reactivestreams:reactive-streams` | 1.0.0 | CC0 | https://github.com/reactive-streams/reactive-streams.git | C |
| `org.slf4j:slf4j-api` | 2.0.17 | MIT | http://www.slf4j.org | C |

### Annotation processor (build only) (27)

| Dependency | Version | License | Source | From |
|---|---|---|---|---|
| `androidx.annotation:annotation` | 1.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.room:room-common` | 2.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.room:room-compiler` | 2.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.room:room-migration` | 2.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `com.google.auto:auto-common` | 0.10 | Apache-2.0 | http://github.com/google/auto | C |
| `com.google.auto.value:auto-value-annotations` | 1.6.3 | Apache-2.0 | http://github.com/google/auto | C |
| `com.google.code.findbugs:jsr305` | 3.0.2 | Apache-2.0 | https://code.google.com/p/jsr-305/ | C |
| `com.google.code.gson:gson` | 2.8.0 | Apache-2.0 | https://github.com/google/gson/ | C |
| `com.google.errorprone:error_prone_annotations` | 2.0.18 | Apache-2.0 | https://github.com/google/error-prone | C |
| `com.google.guava:guava` | 23.5-jre | Apache-2.0 | https://github.com/google/guava | C |
| `com.google.j2objc:j2objc-annotations` | 1.1 | Apache-2.0 | https://github.com/google/j2objc/ | C |
| `com.ibm.icu:icu4j` | 58.2 | Unicode/ICU License | http://source.icu-project.org/repos/icu/trunk/icu4j | C |
| `com.squareup:javapoet` | 1.8.0 | Apache-2.0 | http://github.com/square/javapoet/ | C |
| `commons-codec:commons-codec` | 1.10 | Apache-2.0 | http://svn.apache.org/viewvc/commons/proper/codec/trunk | C |
| `org.abego.treelayout:org.abego.treelayout.core` | 1.0.3 | BSD 3-Clause "New" or "Revised" License (BSD-3-Clause) | https://github.com/abego/treelayout | C |
| `org.antlr:ST4` | 4.0.8 | BSD licence | https://github.com/antlr/stringtemplate4.git | C |
| `org.antlr:antlr-runtime` | 3.5.2 | BSD licence | http://www.antlr.org | C |
| `org.antlr:antlr4` | 4.7.1 | The BSD License | http://www.antlr.org | C |
| `org.antlr:antlr4-runtime` | 4.7.1 | The BSD License | https://github.com/antlr/antlr4/tree/master | C |
| `org.checkerframework:checker-qual` | 2.0.0 | GNU General Public License, version 2 (GPL2), with the classpath exception; The MIT License | https://github.com/typetools/checker-framework.git | C |
| `org.codehaus.mojo:animal-sniffer-annotations` | 1.14 | MIT license | http://fisheye.codehaus.org/browse/mojo/tags/animal-sniffer-parent-1.14 | C |
| `org.glassfish:javax.json` | 1.0.4 | Dual license consisting of the CDDL v1.1 and GPL v2 | http://jsonp.java.net | C |
| `org.jetbrains:annotations` | 13.0 | Apache-2.0 | https://github.com/JetBrains/intellij-community | C |
| `org.jetbrains.kotlin:kotlin-stdlib` | 1.3.31 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jetbrains.kotlin:kotlin-stdlib-common` | 1.3.31 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jetbrains.kotlinx:kotlinx-metadata-jvm` | 0.0.5 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.xerial:sqlite-jdbc` | 3.25.2 | Apache-2.0 | https://github.com/xerial/sqlite-jdbc | C |

### Unit tests (111)

| Dependency | Version | License | Source | From |
|---|---|---|---|---|
| `ai.djl:api` | 0.33.0 | Apache-2.0 | https://github.com/deepjavalibrary/djl | C |
| `ai.djl:bom` | 0.33.0 | Apache-2.0 | https://github.com/deepjavalibrary/djl | C |
| `ai.djl.android:core` | 0.33.0 | Apache-2.0 | https://github.com/deepjavalibrary/djl | C |
| `ai.djl.android:tokenizer-native` | 0.33.0 | Apache-2.0 | https://github.com/deepjavalibrary/djl | C |
| `ai.djl.huggingface:tokenizers` | 0.33.0 | Apache-2.0 | https://github.com/deepjavalibrary/djl | C |
| `androidx.activity:activity` | 1.5.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.annotation:annotation` | 1.3.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.annotation:annotation-experimental` | 1.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.appcompat:appcompat` | 1.5.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.appcompat:appcompat-resources` | 1.5.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.arch.core:core-common` | 2.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.arch.core:core-runtime` | 2.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.cardview:cardview` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.collection:collection` | 1.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.concurrent:concurrent-futures` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.constraintlayout:constraintlayout` | 2.0.1 | Apache-2.0 | https://android.googlesource.com/platform/tools/sherpa | G |
| `androidx.constraintlayout:constraintlayout-solver` | 2.0.1 | Apache-2.0 | https://android.googlesource.com/platform/tools/sherpa | G |
| `androidx.coordinatorlayout:coordinatorlayout` | 1.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.core:core` | 1.8.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.core:core-ktx` | 1.8.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.core:core-splashscreen` | 1.0.1 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.cursoradapter:cursoradapter` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.customview:customview` | 1.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.documentfile:documentfile` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.drawerlayout:drawerlayout` | 1.1.1 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.dynamicanimation:dynamicanimation` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.emoji2:emoji2` | 1.2.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.emoji2:emoji2-views-helper` | 1.2.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.exifinterface:exifinterface` | 1.3.7 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.fragment:fragment` | 1.3.6 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.interpolator:interpolator` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.legacy:legacy-support-core-utils` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.lifecycle:lifecycle-common` | 2.5.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.lifecycle:lifecycle-extensions` | 2.2.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.lifecycle:lifecycle-livedata` | 2.2.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.lifecycle:lifecycle-livedata-core` | 2.5.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.lifecycle:lifecycle-process` | 2.4.1 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.lifecycle:lifecycle-runtime` | 2.5.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.lifecycle:lifecycle-service` | 2.2.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.lifecycle:lifecycle-viewmodel` | 2.5.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.lifecycle:lifecycle-viewmodel-savedstate` | 2.5.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.loader:loader` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.localbroadcastmanager:localbroadcastmanager` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.preference:preference` | 1.1.0-alpha02 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.print:print` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.recyclerview:recyclerview` | 1.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.resourceinspection:resourceinspection-annotation` | 1.0.1 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.room:room-common` | 2.2.5 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.room:room-guava` | 2.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.room:room-migration` | 2.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.room:room-runtime` | 2.2.5 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.room:room-rxjava2` | 2.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.room:room-testing` | 2.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.savedstate:savedstate` | 1.2.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.sqlite:sqlite` | 2.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.sqlite:sqlite-framework` | 2.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.startup:startup-runtime` | 1.1.1 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.tracing:tracing` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.transition:transition` | 1.2.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.vectordrawable:vectordrawable` | 1.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.vectordrawable:vectordrawable-animated` | 1.1.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.versionedparcelable:versionedparcelable` | 1.1.1 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.viewpager:viewpager` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.viewpager2:viewpager2` | 1.0.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.work:work-runtime` | 2.7.1 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `com.github.amitshekhariitbhu:PRDownloader` | 1.0.2 | Apache-2.0 (repo) | https://github.com/amitshekhariitbhu/PRDownloader | J |
| `com.github.gkonovalov.android-vad:silero` | 2.0.10 | MIT (repo) | https://github.com/gkonovalov/android-vad | J |
| `com.github.pemistahl:lingua` | 1.2.2 | Apache-2.0 | https://github.com/pemistahl/lingua/tree/main | C |
| `com.github.stephenc.jcip:jcip-annotations` | 1.0-1 | Apache-2.0 | http://github.com/stephenc/jcip-annotations/tree/master/ | C |
| `com.github.worker8:RadioGroupPlus` | 1.0.1 | MIT (repo) | https://github.com/worker8/RadioGroupPlus | J |
| `com.google.android.material:material` | 1.9.0 | Apache-2.0 | https://github.com/material-components/material-components-android | G |
| `com.google.code.findbugs:jsr305` | 3.0.2 | Apache-2.0 | https://code.google.com/p/jsr-305/ | C |
| `com.google.code.gson:gson` | 2.14.0 | Apache-2.0 | https://github.com/google/gson/ | C |
| `com.google.errorprone:error_prone_annotations` | 2.48.0 | Apache-2.0 | https://github.com/google/error-prone | C |
| `com.google.guava:failureaccess` | 1.0.1 | Apache-2.0 | https://github.com/google/guava | C |
| `com.google.guava:guava` | 27.0.1-android | Apache-2.0 | https://github.com/google/guava | C |
| `com.google.guava:listenablefuture` | 9999.0-empty-to-avoid-conflict-with-guava | Apache-2.0 | https://github.com/google/guava | C |
| `com.google.j2objc:j2objc-annotations` | 1.1 | Apache-2.0 | https://github.com/google/j2objc/ | C |
| `com.google.protobuf:protobuf-javalite` | 4.33.5 | BSD-3-Clause | https://github.com/protocolbuffers/protobuf | C |
| `com.microsoft.onnxruntime:onnxruntime-android` | 1.30.0 | MIT License | http://github.com/microsoft/onnxruntime | C |
| `com.microsoft.onnxruntime:onnxruntime-extensions-android` | 0.13.0 | MIT License | http://github.com/microsoft/onnxruntime-extensions | C |
| `com.nimbusds:nimbus-jose-jwt` | 5.1 | Apache-2.0 | https://bitbucket.org/connect2id/nimbus-jose-jwt | C |
| `com.squareup.moshi:moshi` | 1.13.0 | Apache-2.0 | https://github.com/square/moshi/ | C |
| `com.squareup.moshi:moshi-kotlin` | 1.13.0 | Apache-2.0 | https://github.com/square/moshi/ | C |
| `com.squareup.okio:okio` | 2.10.0 | Apache-2.0 | https://github.com/square/okio/ | C |
| `commons-codec:commons-codec` | 1.17.1 | Apache-2.0 | https://github.com/apache/commons-codec | C |
| `commons-io:commons-io` | 2.16.1 | Apache-2.0 | https://gitbox.apache.org/repos/asf?p=commons-io.git | C |
| `io.reactivex.rxjava2:rxjava` | 2.0.6 | Apache-2.0 | https://github.com/ReactiveX/RxJava.git | C |
| `it.unimi.dsi:fastutil` | 8.5.8 | Apache-2.0 | https://github.com/vigna/fastutil | C |
| `junit:junit` | 4.12 | Eclipse Public License 1.0 | http://github.com/junit-team/junit/tree/master | C |
| `net.java.dev.jna:jna` | 5.14.0 | LGPL-2.1-or-later; Apache-2.0 | https://github.com/java-native-access/jna | C |
| `net.minidev:accessors-smart` | 1.2 | Apache-2.0 | https://github.com/netplex/json-smart-v2 | C |
| `org.apache.commons:commons-compress` | 1.27.1 | Apache-2.0 | https://gitbox.apache.org/repos/asf?p=commons-compress.git | C |
| `org.bouncycastle:bcprov-jdk15to18` | 1.83 | Bouncy Castle Licence | https://github.com/bcgit/bc-java | C |
| `org.checkerframework:checker-compat-qual` | 2.5.2 | GNU General Public License, version 2 (GPL2), with the classpath exception; The MIT License | https://github.com/typetools/checker-framework.git | C |
| `org.codehaus.mojo:animal-sniffer-annotations` | 1.17 | MIT license | https://github.com/mojohaus/animal-sniffer | C |
| `org.hamcrest:hamcrest-core` | 1.3 | New BSD License | https://github.com/hamcrest/JavaHamcrest | C |
| `org.jetbrains:annotations` | 13.0 | Apache-2.0 | https://github.com/JetBrains/intellij-community | C |
| `org.jetbrains.kotlin:kotlin-bom` | 2.2.0 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jetbrains.kotlin:kotlin-reflect` | 2.2.0 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jetbrains.kotlin:kotlin-stdlib` | 2.2.0 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jetbrains.kotlin:kotlin-stdlib-common` | 2.2.0 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jetbrains.kotlin:kotlin-stdlib-jdk7` | 2.2.0 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jetbrains.kotlin:kotlin-stdlib-jdk8` | 2.2.0 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jetbrains.kotlinx:kotlinx-coroutines-android` | 1.6.1 | Apache-2.0 | https://github.com/Kotlin/kotlinx.coroutines | C |
| `org.jetbrains.kotlinx:kotlinx-coroutines-bom` | 1.6.1 | Apache-2.0 | https://github.com/Kotlin/kotlinx.coroutines | C |
| `org.jetbrains.kotlinx:kotlinx-coroutines-core` | 1.6.1 | Apache-2.0 | https://github.com/Kotlin/kotlinx.coroutines | C |
| `org.jetbrains.kotlinx:kotlinx-coroutines-core-jvm` | 1.6.1 | Apache-2.0 | https://github.com/Kotlin/kotlinx.coroutines | C |
| `org.ow2.asm:asm` | 5.0.4 | BSD | http://svn.forge.objectweb.org/cgi-bin/viewcvs.cgi/asm/trunk/ | C |
| `org.reactivestreams:reactive-streams` | 1.0.0 | CC0 | https://github.com/reactive-streams/reactive-streams.git | C |
| `org.slf4j:slf4j-api` | 2.0.17 | MIT | http://www.slf4j.org | C |

### Instrumented tests (13)

| Dependency | Version | License | Source | From |
|---|---|---|---|---|
| `androidx.annotation:annotation` | 1.3.0 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `androidx.test:monitor` | 1.2.0 | Apache-2.0 | https://developer.android.com/testing | G |
| `androidx.test:runner` | 1.2.0 | Apache-2.0 | https://developer.android.com/testing | G |
| `androidx.test.espresso:espresso-core` | 3.2.0 | Apache-2.0 | https://developer.android.com/testing | G |
| `androidx.test.espresso:espresso-idling-resource` | 3.2.0 | Apache-2.0 | https://developer.android.com/testing | G |
| `com.google.code.findbugs:jsr305` | 3.0.2 | Apache-2.0 | https://code.google.com/p/jsr-305/ | C |
| `com.squareup:javawriter` | 2.1.1 | Apache-2.0 | http://github.com/square/javawriter/ | C |
| `javax.inject:javax.inject` | 1 | Apache-2.0 | http://code.google.com/p/atinject/source/checkout | C |
| `junit:junit` | 4.12 | Eclipse Public License 1.0 | http://github.com/junit-team/junit/tree/master | C |
| `net.sf.kxml:kxml2` | 2.3.0 | BSD style; Public Domain | http://kxml.cvs.sourceforge.net/viewvc/kxml/kxml2/ | C |
| `org.hamcrest:hamcrest-core` | 1.3 | New BSD License | https://github.com/hamcrest/JavaHamcrest | C |
| `org.hamcrest:hamcrest-integration` | 1.3 | New BSD License | https://github.com/hamcrest/JavaHamcrest | C |
| `org.hamcrest:hamcrest-library` | 1.3 | New BSD License | https://github.com/hamcrest/JavaHamcrest | C |

### Build plugins (125)

| Dependency | Version | License | Source | From |
|---|---|---|---|---|
| `androidx.databinding:databinding-common` | 8.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `androidx.databinding:databinding-compiler-common` | 8.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android:signflinger` | 8.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android:zipflinger` | 8.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.databinding:baseLibrary` | 8.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools:annotations` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools:common` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools:dvlib` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools:repository` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools:sdk-common` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools:sdklib` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.analytics-library:crash` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.analytics-library:protos` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.analytics-library:shared` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.analytics-library:tracker` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.build:aapt2-proto` | 8.2.2-10154469 | Apache-2.0 | https://android.googlesource.com/platform/tools/base | G |
| `com.android.tools.build:aaptcompiler` | 8.2.2 | Apache-2.0 | https://android.googlesource.com/platform/tools/base | G |
| `com.android.tools.build:apksig` | 8.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.build:apkzlib` | 8.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.build:builder` | 8.2.2 | Apache-2.0 | https://android.googlesource.com/platform/tools/base | G |
| `com.android.tools.build:builder-model` | 8.2.2 | Apache-2.0 | https://android.googlesource.com/platform/tools/base | G |
| `com.android.tools.build:builder-test-api` | 8.2.2 | Apache-2.0 | https://android.googlesource.com/platform/tools/base | G |
| `com.android.tools.build:bundletool` | 1.15.2 | Apache-2.0 | https://github.com/google/bundletool | G |
| `com.android.tools.build:gradle` | 8.2.2 | Apache-2.0 | https://android.googlesource.com/platform/tools/base | G |
| `com.android.tools.build:gradle-api` | 8.2.2 | Apache-2.0 | https://android.googlesource.com/platform/tools/base | G |
| `com.android.tools.build:gradle-settings-api` | 8.2.2 | Apache-2.0 | https://android.googlesource.com/platform/tools/base | G |
| `com.android.tools.build:manifest-merger` | 31.2.2 | Apache-2.0 | https://android.googlesource.com/platform/tools/base | G |
| `com.android.tools.build:transform-api` | 2.0.0-deprecated-use-gradle-api | Apache-2.0 | https://android.googlesource.com/platform/tools/base | G |
| `com.android.tools.build.jetifier:jetifier-core` | 1.0.0-beta10 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `com.android.tools.build.jetifier:jetifier-processor` | 1.0.0-beta10 | Apache-2.0 | https://cs.android.com/androidx/platform/frameworks/support | G |
| `com.android.tools.ddms:ddmlib` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.layoutlib:layoutlib-api` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.lint:lint-model` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.lint:lint-typedef-remover` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.utp:android-device-provider-ddmlib-proto` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.utp:android-device-provider-gradle-proto` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.utp:android-test-plugin-host-additional-test-output-proto` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.utp:android-test-plugin-host-apk-installer-proto` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.utp:android-test-plugin-host-coverage-proto` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.utp:android-test-plugin-host-emulator-control-proto` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.utp:android-test-plugin-host-logcat-proto` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.utp:android-test-plugin-host-retention-proto` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.android.tools.utp:android-test-plugin-result-listener-gradle-proto` | 31.2.2 | Apache-2.0 | http://tools.android.com/ | G |
| `com.google.android:annotations` | 4.1.1.4 | Apache-2.0 | https://android.git.kernel.org/ | C |
| `com.google.api.grpc:proto-google-common-protos` | 2.0.1 | Apache-2.0 | https://github.com/googleapis/java-iam/proto-google-common-protos | C |
| `com.google.auto.value:auto-value-annotations` | 1.6.2 | Apache-2.0 | http://github.com/google/auto | C |
| `com.google.code.findbugs:jsr305` | 3.0.2 | Apache-2.0 | https://code.google.com/p/jsr-305/ | C |
| `com.google.code.gson:gson` | 2.10 | Apache-2.0 | https://github.com/google/gson/ | C |
| `com.google.crypto.tink:tink` | 1.7.0 | Apache-2.0 | https://github.com/google/tink.git | C |
| `com.google.dagger:dagger` | 2.28.3 | Apache-2.0 | https://github.com/google/dagger/ | C |
| `com.google.errorprone:error_prone_annotations` | 2.11.0 | Apache-2.0 | https://github.com/google/error-prone | C |
| `com.google.flatbuffers:flatbuffers-java` | 1.12.0 | Apache License V2.0 | https://github.com/google/flatbuffers | C |
| `com.google.guava:failureaccess` | 1.0.1 | Apache-2.0 | https://github.com/google/guava | C |
| `com.google.guava:guava` | 31.1-jre | Apache-2.0 | https://github.com/google/guava | C |
| `com.google.guava:listenablefuture` | 9999.0-empty-to-avoid-conflict-with-guava | Apache-2.0 | https://github.com/google/guava | C |
| `com.google.j2objc:j2objc-annotations` | 1.3 | Apache-2.0 | https://github.com/google/j2objc/ | C |
| `com.google.jimfs:jimfs` | 1.1 | Apache-2.0 | http://github.com/google/jimfs/ | C |
| `com.google.protobuf:protobuf-java` | 3.19.3 | 3-Clause BSD License | https://github.com/protocolbuffers/protobuf | C |
| `com.google.protobuf:protobuf-java-util` | 3.19.3 | 3-Clause BSD License | https://github.com/protocolbuffers/protobuf | C |
| `com.google.testing.platform:core-proto` | 0.0.8-alpha08 | Apache-2.0 | https://developer.android.com/testing | G |
| `com.googlecode.juniversalchardet:juniversalchardet` | 1.0.3 | Mozilla Public License 1.1 (MPL 1.1) | http://code.google.com/p/juniversalchardet/source/browse/ | C |
| `com.squareup:javapoet` | 1.10.0 | Apache-2.0 | http://github.com/square/javapoet/ | C |
| `com.squareup:javawriter` | 2.5.0 | Apache-2.0 | http://github.com/square/javawriter/ | C |
| `com.sun.activation:javax.activation` | 1.2.0 | CDDL/GPLv2+CE | https://github.com/javaee/activation | C |
| `com.sun.istack:istack-commons-runtime` | 3.0.8 | Eclipse Distribution License - v 1.0 | https://github.com/eclipse-ee4j/jaxb-istack-commons | C |
| `com.sun.xml.fastinfoset:FastInfoset` | 1.2.16 | Apache-2.0; Eclipse Distribution License - v 1.0 | https://github.com/eclipse-ee4j/jaxb-fi | C |
| `commons-codec:commons-codec` | 1.11 | Apache-2.0 | http://svn.apache.org/viewvc/commons/proper/codec/trunk | C |
| `commons-io:commons-io` | 2.4 | Apache-2.0 | http://svn.apache.org/viewvc/commons/proper/io/trunk | C |
| `commons-logging:commons-logging` | 1.2 | Apache-2.0 | http://svn.apache.org/repos/asf/commons/proper/logging/trunk | C |
| `io.grpc:grpc-api` | 1.45.1 | Apache-2.0 | https://github.com/grpc/grpc-java | C |
| `io.grpc:grpc-context` | 1.45.1 | Apache-2.0 | https://github.com/grpc/grpc-java | C |
| `io.grpc:grpc-core` | 1.45.1 | Apache-2.0 | https://github.com/grpc/grpc-java | C |
| `io.grpc:grpc-netty` | 1.45.1 | Apache-2.0 | https://github.com/grpc/grpc-java | C |
| `io.grpc:grpc-protobuf` | 1.45.1 | Apache-2.0 | https://github.com/grpc/grpc-java | C |
| `io.grpc:grpc-protobuf-lite` | 1.45.1 | Apache-2.0 | https://github.com/grpc/grpc-java | C |
| `io.grpc:grpc-stub` | 1.45.1 | Apache-2.0 | https://github.com/grpc/grpc-java | C |
| `io.netty:netty-buffer` | 4.1.72.Final | Apache-2.0 | https://github.com/netty/netty | C |
| `io.netty:netty-codec` | 4.1.72.Final | Apache-2.0 | https://github.com/netty/netty | C |
| `io.netty:netty-codec-http` | 4.1.72.Final | Apache-2.0 | https://github.com/netty/netty | C |
| `io.netty:netty-codec-http2` | 4.1.72.Final | Apache-2.0 | https://github.com/netty/netty | C |
| `io.netty:netty-codec-socks` | 4.1.72.Final | Apache-2.0 | https://github.com/netty/netty | C |
| `io.netty:netty-common` | 4.1.72.Final | Apache-2.0 | https://github.com/netty/netty | C |
| `io.netty:netty-handler` | 4.1.72.Final | Apache-2.0 | https://github.com/netty/netty | C |
| `io.netty:netty-handler-proxy` | 4.1.72.Final | Apache-2.0 | https://github.com/netty/netty | C |
| `io.netty:netty-resolver` | 4.1.72.Final | Apache-2.0 | https://github.com/netty/netty | C |
| `io.netty:netty-tcnative-classes` | 2.0.46.Final | Apache-2.0 (project; not in POM, not checked) | https://github.com/netty/netty-tcnative | C |
| `io.netty:netty-transport` | 4.1.72.Final | Apache-2.0 | https://github.com/netty/netty | C |
| `io.perfmark:perfmark-api` | 0.23.0 | Apache-2.0 | https://github.com/perfmark/perfmark | C |
| `jakarta.activation:jakarta.activation-api` | 1.2.1 | EDL 1.0 | https://github.com/eclipse-ee4j/jaf | C |
| `jakarta.xml.bind:jakarta.xml.bind-api` | 2.3.2 | Eclipse Distribution License - v 1.0 | https://github.com/eclipse-ee4j/jaxb-api.git | C |
| `javax.annotation:javax.annotation-api` | 1.3.2 | CDDL + GPLv2 with classpath exception | https://github.com/javaee/javax.annotation | C |
| `javax.inject:javax.inject` | 1 | Apache-2.0 | http://code.google.com/p/atinject/source/checkout | C |
| `net.java.dev.jna:jna` | 5.6.0 | LGPL, version 2.1; Apache License v2.0 | https://github.com/java-native-access/jna | C |
| `net.java.dev.jna:jna-platform` | 5.6.0 | LGPL, version 2.1; Apache License v2.0 | https://github.com/java-native-access/jna | C |
| `net.sf.jopt-simple:jopt-simple` | 4.9 | The MIT License | http://github.com/pholser/jopt-simple | C |
| `net.sf.kxml:kxml2` | 2.3.0 | BSD style; Public Domain | http://kxml.cvs.sourceforge.net/viewvc/kxml/kxml2/ | C |
| `org.apache.commons:commons-compress` | 1.21 | Apache-2.0 | https://gitbox.apache.org/repos/asf?p=commons-compress.git | C |
| `org.apache.httpcomponents:httpclient` | 4.5.14 | Apache-2.0 | http://hc.apache.org/httpcomponents-client-ga | C |
| `org.apache.httpcomponents:httpcore` | 4.4.16 | Apache-2.0 | http://hc.apache.org/httpcomponents-core-ga | C |
| `org.apache.httpcomponents:httpmime` | 4.5.6 | Apache-2.0 | http://hc.apache.org/httpcomponents-client | C |
| `org.bitbucket.b_c:jose4j` | 0.7.0 | Apache-2.0 | https://bitbucket.org/b_c/jose4j | C |
| `org.bouncycastle:bcpkix-jdk15on` | 1.67 | Bouncy Castle Licence | https://github.com/bcgit/bc-java | C |
| `org.bouncycastle:bcprov-jdk15on` | 1.67 | Bouncy Castle Licence | https://github.com/bcgit/bc-java | C |
| `org.checkerframework:checker-qual` | 3.12.0 | The MIT License | https://github.com/typetools/checker-framework.git | C |
| `org.codehaus.mojo:animal-sniffer-annotations` | 1.19 | MIT license | https://github.com/mojohaus/animal-sniffer | C |
| `org.glassfish.jaxb:jaxb-runtime` | 2.3.2 | Eclipse Distribution License - v 1.0 | https://github.com/eclipse-ee4j/jaxb-ri.git | C |
| `org.glassfish.jaxb:txw2` | 2.3.2 | Eclipse Distribution License - v 1.0 | https://github.com/eclipse-ee4j/jaxb-ri.git | C |
| `org.jdom:jdom2` | 2.0.6 | Similar to Apache License but with the acknowledgment clause removed | https://github.com//hunterhacker/jdom | C |
| `org.jetbrains:annotations` | 13.0 | Apache-2.0 | https://github.com/JetBrains/intellij-community | C |
| `org.jetbrains.intellij.deps:trove4j` | 1.0.20200330 | GNU LESSER GENERAL PUBLIC LICENSE 2.1 | https://github.com/JetBrains/intellij-deps-trove4j | C |
| `org.jetbrains.kotlin:kotlin-reflect` | 1.9.0 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jetbrains.kotlin:kotlin-stdlib` | 1.9.0 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jetbrains.kotlin:kotlin-stdlib-common` | 1.9.0 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jetbrains.kotlin:kotlin-stdlib-jdk7` | 1.9.0 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jetbrains.kotlin:kotlin-stdlib-jdk8` | 1.9.0 | Apache-2.0 | https://github.com/JetBrains/kotlin | C |
| `org.jvnet.staxex:stax-ex` | 1.8.1 | Eclipse Distribution License - v 1.0 | https://github.com/eclipse-ee4j/jaxb-stax-ex | C |
| `org.ow2.asm:asm` | 9.2 | BSD-3-Clause | https://gitlab.ow2.org/asm/asm/ | C |
| `org.ow2.asm:asm-analysis` | 9.2 | BSD-3-Clause | https://gitlab.ow2.org/asm/asm/ | C |
| `org.ow2.asm:asm-commons` | 9.2 | BSD-3-Clause | https://gitlab.ow2.org/asm/asm/ | C |
| `org.ow2.asm:asm-tree` | 9.2 | BSD-3-Clause | https://gitlab.ow2.org/asm/asm/ | C |
| `org.ow2.asm:asm-util` | 9.2 | BSD-3-Clause | https://gitlab.ow2.org/asm/asm/ | C |
| `org.slf4j:slf4j-api` | 1.7.30 | MIT License | http://www.slf4j.org | C |
| `org.tensorflow:tensorflow-lite-metadata` | 0.1.0-rc2 | Apache-2.0 (project; not in POM, not checked) | https://github.com/tensorflow/tflite-support | C |
| `xerces:xercesImpl` | 2.12.0 | Apache-2.0 | https://svn.apache.org/repos/asf/xerces/java/ | C |
| `xml-apis:xml-apis` | 1.4.01 | Apache-2.0; The SAX License; The W3C License | https://svn.apache.org/viewvc/xml/commons/tags/xml-commons-external-1_4_01/ | C |

Plus one local file dependency: `app/libs/sqlite4java-android-release.aar` (Apache-2.0 per its source headers, `github.com/niedev/sqlite4java`).

## Appendix C. Binaries and submodules (check 2)

### Committed in this repository

| File | SHA-256 | Origin | Source public | Rebuildable |
|---|---|---|---|---|
| `app/libs/sqlite4java-android-release.aar` | `2a333aafa608c45f3cf49e7ef31c36e8b160a47bfd1ea5379a917810ada0437b` | Upstream author build of niedev/sqlite4java | Yes | Likely; not byte-identical (F16) |
| `app/src/main/assets/fasttext.ftz` | `8f3472cfe8738a7b6099e8e999c3cbfae0dcd15696aac7d7738a8039db603e83` | fastText `lid.176.ftz` | Code and data sources | Training not reproducible here |
| `app/src/main/assets/sentencepiece_bpe.model` | `14bb8dfb35c0ffdea7bc01e56cea38b9e3d5efcdcb9c251d6b40538e1aab555a` | NLLB-200 tokenizer (F6) | No training corpus | Not needed; remove |
| `app/src/main/res/font/noto_sans.ttf` | `9e9b4c53bd25cad9c04d370f133a5e32d166d0d54e2a9ad6cba4a31fcd382d5b` | Google font, Apache-2.0 (name table) | Yes (Google Fonts) | Not checked |
| `app/src/main/res/font/nunito.ttf` | `96a2bf793dd663407f49bcd219fe5abca8d52ce98d47b6063e3843db5d17bcdd` | Nunito family, OFL-1.1 (name table) | Yes (Google Fonts) | Not checked |
| `app/src/main/res/font/nunito_extralight.ttf` | `eca5c75058dae70355d7bc25e4b49589abf2368ee89662e20598e1e06a6faa96` | Nunito family, OFL-1.1 (name table) | Yes (Google Fonts) | Not checked |
| `app/src/main/res/font/nunito_light.ttf` | `96b900d3784934d96b0f0414282992ffb1b9394b4913e1b8e6b956f8e45e6a4b` | Nunito family, OFL-1.1 (name table) | Yes (Google Fonts) | Not checked |
| `app/src/main/res/font/nunito_sans.ttf` | `395ac4c81079fac171fb751963c4e0311e066f66d2a19945e62dc861a57b83f9` | Nunito family, OFL-1.1 (name table) | Yes (Google Fonts) | Not checked |
| `app/src/main/res/font/nunito_sans_extralight.ttf` | `342ce16f9d85f3fba11149c3028fe71ce4c1077a116c3eaed97ebc03e619dc17` | Nunito family, OFL-1.1 (name table) | Yes (Google Fonts) | Not checked |
| `app/src/main/res/font/nunito_sans_light.ttf` | `9b118c716319ec4b7e0c40b755fa7a0734d4a3293f91d31a143a00dcb2d19867` | Nunito family, OFL-1.1 (name table) | Yes (Google Fonts) | Not checked |
| `app/src/main/res/font/nunito_sans_semibold.ttf` | `d54bada6751d29ab7575a2c4c1edb06aab3339efa4c90c058a0aaa9b49f73170` | Nunito family, OFL-1.1 (name table) | Yes (Google Fonts) | Not checked |
| `app/src/main/res/font/nunito_semibold.ttf` | `8ce3a07cd06619ca3473fda49084f4fcf6c6b0afd6ecc1c19f0dae9535e7053d` | Nunito family, OFL-1.1 (name table) | Yes (Google Fonts) | Not checked |
| `app/src/main/res/font/roboto_medium.ttf` | `f205cc511821ea56078a105557fcea6253129404d411c997e1866fbd006abb68` | Google font, Apache-2.0 (name table) | Yes (Google Fonts) | Not checked |
| `gradle/wrapper/gradle-wrapper.jar` | `381dff8aa434499aa93bc25572b049c8c586a67faff2c02f375e4f23e17e49de` | Official Gradle 4.6 wrapper | Yes | Yes |

`images/*.png` are README artwork and are not listed.

### Submodules

SHA-256 is of `git archive` of the pinned commit.

| Submodule (pinned commit) | SHA-256 of tree | License | Relation to upstream |
|---|---|---|---|
| `niedev/sentencepiece` `d4fd0d230394` | `3cbeecada77363945c2861fe5409ef18b081f5b4459db2bf6a8eab261ce94a41` | Apache-2.0 | Fork; changes not isolated |
| `niedev/bergamot-translator` `2e059c32c4a4` | `6a8057a70db161beb09a8b29a956c635d354ac55b73f6e0aceede9f1472c295f` | MPL-2.0 | Fork; only submodule list and CI differ |
| `niedev/protobuf` `31fef64d9d9d` | `5e3b76600cbaf4f2c905efab202ba4327447ffe92457dd6cdfbf0783fc5769cd` | BSD-3-Clause | Fork of 3.14.0; diff not checked |
| `niedev/fastText` `1142dc4c4ecb` | `a7d6d7cc254e96fc667c53a6c503071e095053b4de689b72c0533f000b2de252` | MIT | Equals facebookresearch/fastText |
| `niedev/marian-dev (nested)` `2781d735d4a1` | `90f7b188d7c7d4945d1f2a24e1beb1334427bc072b77c86317f14693166a6892` | MIT | Equals browsermt/marian-dev |
| `niedev/ssplit-cpp (nested)` `33db900f52e0` | `38b9fb01d71c30f8501571ef35af02234373ea3396e615ea1f0b021f704fa85f` | Apache-2.0; prefix data LGPL-2.1 | Fork; only FindPCRE2.cmake differs |
| `browsermt/sentencepiece (nested)` `ae41b7740d70` | `ea294bd184b95db3364a979d2622b78260f08059a345c67b419372035e465e64` | Apache-2.0 | Used by Marian |
| `kpu/intgemm (nested)` `f7401513da71` | `f1b7894f9d6ce6ef13a2899d69070c3147633cb49b25d2b678a99389c5e3799c` | MIT | Upstream |
| `google/ruy (nested)` `2d950b3bfa7e` | `cda7170eb1378a7e82b675dca8cb5f5174d53c8471d7dd9567976f9099c37d8a` | Apache-2.0 | Upstream |
| `browsermt/simd_utils (nested)` `d0793d86aea9` | `e83dc49c6c4efbe7a5e5d5a183ecf04f1f65a333833d6fe9cd8dab9d49ff2075` | BSD-2-Clause | Upstream |
| `pytorch/cpuinfo (nested)` `5916273f79a2` | `e9f71f71a9837768e96b330c9092534c8ac1d3d46f0731534a44bfeb19c7dad2` | BSD-2-Clause | Upstream |

Also downloaded during the build: PCRE2 10.39 (BSD; unpinned, F17). Submodules not needed for the Android arm64 build (tests, x86 and CUDA parts) were not fetched.

Binary files inside the submodules (test models and Unicode normalisation tables):

| File | SHA-256 |
|---|---|
| `sentencepiece/data/nfkc.bin` | `52f11028ff8a7df3e009d94a8b6a54d4a8a17132efb4ccc1c9a0a41e432bd91e` |
| `sentencepiece/data/nfkc_cf.bin` | `60833ec11201446659c3549c183b18f024c4007628cc6b3a4e91ae007697b826` |
| `sentencepiece/data/nmt_nfkc.bin` | `79372c41389c2b9b29bc171017ab5400e352debd686b02670a42bec709015074` |
| `sentencepiece/data/nmt_nfkc_cf.bin` | `22c292c76f503795f30c85d79d30a7f572fff4f49e00392d2d60f4f93e941a1e` |
| `sentencepiece/python/test/test_ja_model.model` | `e39551e7ab937745b25edf55a7399d3c78948fda1dabca6b1781df2fcec67f65` |
| `sentencepiece/python/test/test_model.model` | `4884d27bf50494e080aa99dbb868f27b68b6a3b6bd128da37ad6057c5e3cf5a2` |
| `ssplit-cpp/nonbreaking_prefixes/nonbreaking_prefix.pt` | `4477f9ad690e262c04bc057f4757e12b16777892f80016539130f3b7eebd58b4` |
| `spm-marian/python/test/test_ja_model.model` | `e39551e7ab937745b25edf55a7399d3c78948fda1dabca6b1781df2fcec67f65` |
| `spm-marian/python/test/test_model.model` | `4884d27bf50494e080aa99dbb868f27b68b6a3b6bd128da37ad6057c5e3cf5a2` |

### Native libraries in the built APK, arm64 (what runs on an S25+)

| Library | SHA-256 in APK | Origin | Source public / rebuildable | URLs in strings |
|---|---|---|---|---|
| `libbergamot_translator_interface.so` | `bbbaa08fc04c15d2df84948610384069d7e9e21dd5532cb5311ae0335490cc79` | Built here from the repo and submodules | Yes / Yes (done for this audit) | A paper citation, toolchain link |
| `libc++_shared.so` | `2124d0b309ee38b258661a36ca5170847b3339e9cb39a45186e68b32555f5667` | NDK 28 C++ runtime | Yes / Yes | None beyond toolchain links |
| `libcache_container_native.so` | `7dea7ac7c04c8bb883fb1fadd7d4afc9f0abad7411ee49929ee24877d8087520` | Built here from the repo and submodules | Yes / Yes (done for this audit) | None beyond toolchain links |
| `libdictionary_translator_interface.so` | `67f3eb9aca426053dee0b2b30652aabf60ea9944a770c594adbb53d304c8203f` | Built here from the repo and submodules | Yes / Yes (done for this audit) | None beyond toolchain links |
| `libdjl_tokenizer.so` | `bf119a4cde9dad4ada7d63186e95f65bbf77204a3fd329d023c73cfa8e88f337` | DJL AAR 0.33.0 | Yes / Yes, not reproduced | One `docs.rs` link |
| `libfasttext-lib.so` | `96b49e8655a501aab8e77cb56aab430f74d1078fd8e6b91d815628216676ee92` | Built here from the repo and submodules | Yes / Yes (done for this audit) | None beyond toolchain links |
| `libonnxruntime.so` | `f325094bdf70c81198747e391d830fcf39dd881a6e916e3d6dd32506b6f9d1e8` | Microsoft AAR 1.30.0 (stripped by the build) | Yes / Yes, not reproduced | **Telemetry collector (F1)**, documentation links |
| `libonnxruntime4j_jni.so` | `401daceca368835065ca6f3eeada2e9a659b5068adad981db600de527e7c6dd7` | Microsoft AAR 1.30.0 | Yes / Yes, not reproduced | None beyond toolchain links |
| `libonnxruntime_extensions4j_jni.so` | `ca456c2a270fb1ead267a6e3cb7f68d46c30847c34445147c65b1d531b6ee22b` | Microsoft extensions AAR 0.13.0 | Yes / Yes, not reproduced | None beyond toolchain links |
| `libortextensions.so` | `f38ca9e042624ed0d44e6e537e75ef6e2604574e56435d84655162f52f1c3be7` | Microsoft extensions AAR 0.13.0 | Yes / Yes, not reproduced | None beyond toolchain links |
| `libsentencepiece-interface.so` | `383cd75a6235880d5f576cf628b6d4fcf02b695b8498088d9df18ee1fccb8bcb` | Built here from the repo and submodules | Yes / Yes (done for this audit) | None beyond toolchain links |
| `libsqlite4java.so` | `e25e695a0f22d47dabbec5a3d83c24df13afa9fa6e4962cdf71b1a2ae2ae33f9` | Committed AAR | Yes / Likely (F16) | None beyond toolchain links |

### Binaries inside dependency archives (all ABIs, plus bundled models)

`classes.jar` files are covered by the artifact hashes below. All come from the public projects in Appendix B; none was rebuilt. The APK also contains the x86, x86_64 and armeabi-v7a copies.

| Archive | Entry | SHA-256 |
|---|---|---|
| tokenizer-native-0.33.0.aar | `jni/arm64-v8a/libdjl_tokenizer.so` | `bf119a4cde9dad4ada7d63186e95f65bbf77204a3fd329d023c73cfa8e88f337` |
| tokenizer-native-0.33.0.aar | `jni/armeabi-v7a/libdjl_tokenizer.so` | `19c0fea3895320f1a2b48189af439611940462390dfb6b31c9b33bdb0b47229d` |
| tokenizer-native-0.33.0.aar | `jni/x86/libdjl_tokenizer.so` | `9ea1ea14d926942639dc20eba789af346dbc92d83f78b53b1b615144ea8475c5` |
| tokenizer-native-0.33.0.aar | `jni/x86_64/libdjl_tokenizer.so` | `9c47922af8a0c2f3c3b44b9341619e9785faa4d370211249a153270b5fbde88c` |
| tokenizers-0.33.0.jar | `native/lib/linux-aarch64/cpu/libtokenizers.so` | `4c6be22b4036733956e5c11100d314c7ab772dd1c25935ab5857dfbb4a8fbabb` |
| tokenizers-0.33.0.jar | `native/lib/linux-x86_64/cpu/libtokenizers.so` | `c07c7554c752b41d8e0c63ea789a8928601d5ce129585a2acdc02427ff882854` |
| tokenizers-0.33.0.jar | `native/lib/osx-aarch64/cpu/libtokenizers.dylib` | `cd2ada163a567bd76e4cc552daecbe04538a90235930f3bcc572031540b227fb` |
| tokenizers-0.33.0.jar | `native/lib/win-x86_64/cpu/libgcc_s_seh-1.dll` | `32ce10abc802edc83c36d62e0e9f9389bab0c4bfeacf01cc98726da81094b80a` |
| tokenizers-0.33.0.jar | `native/lib/win-x86_64/cpu/tokenizers.dll` | `62a4b074c41584784e99b508c5160fec1712a33ca577c16f933127b1a7646f53` |
| tokenizers-0.33.0.jar | `native/lib/win-x86_64/cpu/libstdc++-6.dll` | `a0b8f623f0da655a30873ef7d6b6be0e6942c34535abcaecce142fa0ab1cef4f` |
| tokenizers-0.33.0.jar | `native/lib/win-x86_64/cpu/libwinpthread-1.dll` | `567ca7ae7ecdfb8799b28c41ac3d1a2cc46f4ee2e72c511f027c44250498e893` |
| silero-2.0.10.aar | `assets/silero_vad.onnx` | `a35ebf52fd3ce5f1469b2a36158dba761bc47b973ea3382b3186ca15b1f5af28` |
| protobuf-javalite-4.33.5.jar | `core/java_features_proto-descriptor-set.proto.bin` | `ab7ea7f069d69e9d17f8ef896856f4270a05493ed9e4c99ff568e98f61be4045` |
| onnxruntime-android-1.30.0.aar | `jni/arm64-v8a/libonnxruntime.so` | `df5d25c72a868dca773597c71e2000756d43fe4d70ade516d3693c54e12e0ada` |
| onnxruntime-android-1.30.0.aar | `jni/arm64-v8a/libonnxruntime4j_jni.so` | `0695257178815f8c58c1719ba07d6d5d91a2b339634328cca2a0a98aa7ff2952` |
| onnxruntime-android-1.30.0.aar | `jni/armeabi-v7a/libonnxruntime.so` | `d8c6e57af1848c4b9b2571a8864ac53592e57105dc67fb1e7b9e49828e555279` |
| onnxruntime-android-1.30.0.aar | `jni/armeabi-v7a/libonnxruntime4j_jni.so` | `05c34d683a148da634af1997ee31aa4383307cf1daba0c890f15f2cfff2c3171` |
| onnxruntime-android-1.30.0.aar | `jni/x86/libonnxruntime.so` | `2c140256e58dd8b2a8b93020ee973f8c67500f945053da671239d7ae7425ef7f` |
| onnxruntime-android-1.30.0.aar | `jni/x86/libonnxruntime4j_jni.so` | `21576db11fec50c1698bd6f14c9eaac894c5e1024ee3d162c15aa61a4885d501` |
| onnxruntime-android-1.30.0.aar | `jni/x86_64/libonnxruntime.so` | `f59d4d59d4c71532028d56ab6ca1dae62c3838c7982adfdad7f2560048b89ed9` |
| onnxruntime-android-1.30.0.aar | `jni/x86_64/libonnxruntime4j_jni.so` | `fba30194109597cca36512e86c8f30d18951a0bdaa177ea680b562f9d8ea77a2` |
| onnxruntime-extensions-android-0.13.0.aar | `jni/arm64-v8a/libonnxruntime_extensions4j_jni.so` | `ca456c2a270fb1ead267a6e3cb7f68d46c30847c34445147c65b1d531b6ee22b` |
| onnxruntime-extensions-android-0.13.0.aar | `jni/arm64-v8a/libortextensions.so` | `f38ca9e042624ed0d44e6e537e75ef6e2604574e56435d84655162f52f1c3be7` |
| onnxruntime-extensions-android-0.13.0.aar | `jni/armeabi-v7a/libonnxruntime_extensions4j_jni.so` | `a128accb1d7ae544e30627731ee9434f6ab9b968e49f72ee5718757fe1fd9525` |
| onnxruntime-extensions-android-0.13.0.aar | `jni/armeabi-v7a/libortextensions.so` | `6da6e72cd1c4b12685c59db243897491fe8089947b21800683a730bc16fe3d53` |
| onnxruntime-extensions-android-0.13.0.aar | `jni/x86/libonnxruntime_extensions4j_jni.so` | `e38483f05f5721ee370feb6485b4c2a6984dcf9377073978563d07bc6e42feb8` |
| onnxruntime-extensions-android-0.13.0.aar | `jni/x86/libortextensions.so` | `1265fee695f85ca71c84ddc6e1594da1f8ed3797c2914462aaa0528215a883fe` |
| onnxruntime-extensions-android-0.13.0.aar | `jni/x86_64/libonnxruntime_extensions4j_jni.so` | `9d0141166de2ed5770d2a4f07cec5e2788c55cf8137451a4a6ad07dc27a6ad0d` |
| onnxruntime-extensions-android-0.13.0.aar | `jni/x86_64/libortextensions.so` | `74572fac9ab3f9ab51ad1c622bde65ab4c66288b94345e7abcd4e1cb1b3c6a92` |
| jna-5.14.0.jar | `com/sun/jna/win32-x86/jnidispatch.dll` | `38650a0612730c52580c9f32ff766b44b1c5a426d52e7dd7a53687bf3389ac2c` |
| jna-5.14.0.jar | `com/sun/jna/aix-ppc/libjnidispatch.a` | `993d6799faa5e2c6363e99050c65ef6efea10059b3a07b80d3854d6d3142ca1a` |
| jna-5.14.0.jar | `com/sun/jna/aix-ppc64/libjnidispatch.a` | `66a4b348b959d26a143ce54277330d767ae01f90e36308df09d5d110696445df` |
| jna-5.14.0.jar | `com/sun/jna/darwin-x86-64/libjnidispatch.jnilib` | `12d88138ce3c0a20d4bb3cfbd091b7ccb1f6365a79ab07b2d786a52d104d418e` |
| jna-5.14.0.jar | `com/sun/jna/darwin-aarch64/libjnidispatch.jnilib` | `22139ef060538cccc0e654639ef36d53a96b4f5d8f0b5027116e430fed5e75df` |
| jna-5.14.0.jar | `com/sun/jna/linux-x86/libjnidispatch.so` | `caf3d95b12a6f907fa0b647e1d785c6505415fc266e11733b24eec22da6ae3d9` |
| jna-5.14.0.jar | `com/sun/jna/linux-x86-64/libjnidispatch.so` | `c0ff03e4593fedd2fa96bd76a66ee9dab7a057df8739a7a38133cb5f21d12552` |
| jna-5.14.0.jar | `com/sun/jna/linux-arm/libjnidispatch.so` | `00a35890dde5b4174d6646d1ebdc553bac3b7d99c1a793899eddaa002b5a16a2` |
| jna-5.14.0.jar | `com/sun/jna/linux-armel/libjnidispatch.so` | `257d627bce7ddccf539f8a32dd293e4d0ed8ba64070dab07d5ae40d4932d60a6` |
| jna-5.14.0.jar | `com/sun/jna/linux-aarch64/libjnidispatch.so` | `5c894177c2c4a1a422047886f5f526959e4f1a8c1561bb3cb2277fe0da85b744` |
| jna-5.14.0.jar | `com/sun/jna/linux-ppc/libjnidispatch.so` | `c974c4ec9701655a30d7601389c3b3246447fdbc90240e809b37cb283224a2ff` |
| jna-5.14.0.jar | `com/sun/jna/linux-ppc64le/libjnidispatch.so` | `bb026410e75b3e928cb3ccddc0f9418e3fb40aad1f6c80cf046b72d62e5eb062` |
| jna-5.14.0.jar | `com/sun/jna/linux-mips64el/libjnidispatch.so` | `5e7a37f9cc6c0dc7cfa2b6d0944788c448ff2e87d4aab894a241269a8b6335ed` |
| jna-5.14.0.jar | `com/sun/jna/linux-loongarch64/libjnidispatch.so` | `2e91afb910bf56ca578786861fb87845f7bae1dc91b3ec6374540f3a946f170a` |
| jna-5.14.0.jar | `com/sun/jna/linux-s390x/libjnidispatch.so` | `3f33fab801dc3a43a5d269fa0e8f43e54b0f7e29f02c4821901c62aafb3aee6c` |
| jna-5.14.0.jar | `com/sun/jna/linux-riscv64/libjnidispatch.so` | `938f42166508c30d5b5ed3eb094219f9b2df736b1ea38ed7586c0ce79c12ee97` |
| jna-5.14.0.jar | `com/sun/jna/sunos-x86/libjnidispatch.so` | `7af04db1da25981579214bdcbf761a8cd1ac5a76c9ac95fc226303ee65dfaeba` |
| jna-5.14.0.jar | `com/sun/jna/sunos-x86-64/libjnidispatch.so` | `7af04db1da25981579214bdcbf761a8cd1ac5a76c9ac95fc226303ee65dfaeba` |
| jna-5.14.0.jar | `com/sun/jna/sunos-sparc/libjnidispatch.so` | `58e637222be67679df8f2473967555b9697908e65ca2ddf32719d1d5e35769db` |
| jna-5.14.0.jar | `com/sun/jna/sunos-sparcv9/libjnidispatch.so` | `58e637222be67679df8f2473967555b9697908e65ca2ddf32719d1d5e35769db` |
| jna-5.14.0.jar | `com/sun/jna/freebsd-x86/libjnidispatch.so` | `c1d200c601baf9f26db1b0ba0d152fb517dd929f01cbbe1ac3320bbe40adb827` |
| jna-5.14.0.jar | `com/sun/jna/freebsd-x86-64/libjnidispatch.so` | `13281e25bf8614ab1aeb5f93d32ce4af02d986b0ca49f7692d08fce981eb1d5e` |
| jna-5.14.0.jar | `com/sun/jna/openbsd-x86/libjnidispatch.so` | `c99db52a1c9ffd791ec0dda9b39ad8aec0b7514dce881e230882210dfc9d9fb7` |
| jna-5.14.0.jar | `com/sun/jna/openbsd-x86-64/libjnidispatch.so` | `f15ad5da6b5ab33a9fe51992247fa3fe4da6a6ec0a4678d186611bb1258b4fff` |
| jna-5.14.0.jar | `com/sun/jna/win32-x86-64/jnidispatch.dll` | `69c45175ecfd25af023f96ac0bb2c45e6a95e3ba8a5a50ee7969ccab14825c44` |
| jna-5.14.0.jar | `com/sun/jna/win32-aarch64/jnidispatch.dll` | `b9d1479b9619b7ece4a36b6ae31365ffaf15a1355d4f6da02f8b5f09df2fa82f` |
| kotlinx-coroutines-core-jvm-1.6.1.jar | `DebugProbesKt.bin` | `ae1bee7019cd114f990b01e75316d5c80ec0a1b07d5ca9a7efe7c466f7f9cfe5` |
| sqlite4java-android-release.aar | `jni/arm64-v8a/libc++_shared.so` | `dfdbbc6d633d7d7734271ee3b7a288976393ec0ec38f1fedc99360f266ad5279` |
| sqlite4java-android-release.aar | `jni/arm64-v8a/libsqlite4java.so` | `e25e695a0f22d47dabbec5a3d83c24df13afa9fa6e4962cdf71b1a2ae2ae33f9` |
| sqlite4java-android-release.aar | `jni/armeabi-v7a/libc++_shared.so` | `4d48066957347b4411d72143c5c55758eac6149c2173fad6a7b2841ee6d4f1c6` |
| sqlite4java-android-release.aar | `jni/armeabi-v7a/libsqlite4java.so` | `16f65d0ca6d0709f070c9e57bffeaf7d766ddb5521f3dae67779193144d5bd09` |
| sqlite4java-android-release.aar | `jni/x86_64/libc++_shared.so` | `f137f39c78bff2a2e3e23a46033e82b79631ccf0de5a00f6a3b48f625a5c4356` |
| sqlite4java-android-release.aar | `jni/x86_64/libsqlite4java.so` | `b73b99d0e45290a1e20415a89e66389bd25f6b84f407cf322a864fbf4c26f74c` |
| sqlite4java-android-release.aar | `prefab/modules/sqlite4java/libs/android.arm64-v8a/libsqlite4java.so` | `a78a65468449325ddea196eae1a2fa27de71d536f6b9d37a68d47390576641e2` |
| sqlite4java-android-release.aar | `prefab/modules/sqlite4java/libs/android.armeabi-v7a/libsqlite4java.so` | `7037c82cc679d85f7b00eb5f97556c09116610c9fc3ec919d0b05ed928a5207c` |
| sqlite4java-android-release.aar | `prefab/modules/sqlite4java/libs/android.x86_64/libsqlite4java.so` | `3c993f5fb6b8f307352cb4984022162ed9aa7f5f0ffcee7926e6bf1edd2bb2c6` |

### Runtime artifact files

| File | SHA-256 |
|---|---|
| PRDownloader-1.0.2.aar | `c5dd2ba6d2ba9fcde63e1131b675c0e6a223fffcaf9801478afe60159b1986a1` |
| RadioGroupPlus-1.0.1.aar | `c97785bbfd15a9803eb1827ccec3f346237d5ed1b08ea3e79fd0b5a8fb531308` |
| accessors-smart-1.2.jar | `0c7c265d62fc007124dc32b91336e9c4272651d629bc5fa1a4e4e3bc758eb2e4` |
| activity-1.5.0.aar | `35657bd91b0b024fd5d57eb9b7e6389cf96c98d0a6cdaf8d69c478be103eef25` |
| animal-sniffer-annotations-1.17.jar | `92654f493ecfec52082e76354f0ebf87648dc3d5cec2e3c3cdb947c016747a53` |
| annotation-1.3.0.jar | `97dc45afefe3a1e421da42b8b6e9f90491477c45fc6178203e3a5e8a05ee8553` |
| annotation-experimental-1.1.0.aar | `0157de61a2064047896a058080f3fd67ba57ad9a94857b3f7a363660243e3f90` |
| annotations-13.0.jar | `ace2a10dc8e2d5fd34925ecac03e4988b2c0f851650c94b8cef49ba1bd111478` |
| api-0.33.0.jar | `f69536645360f6475c8696a1a25289b76fa2794fcd5556d274a055b2b561930f` |
| appcompat-1.5.0.aar | `ee3c914528409787069d9ee903243dac0204a09f9119c4f0aa1a2aa92188acac` |
| appcompat-resources-1.5.0.aar | `34511f11765eb4dfb61e7b3285019b6488b10f6a9093b028aa108ca0d33fc8c5` |
| asm-5.0.4.jar | `896618ed8ae62702521a78bc7be42b7c491a08e6920a15f89a3ecdec31e9a220` |
| bcprov-jdk15to18-1.83.jar | `048f19e51557d7c08ae9de683cf5ce2b32fda49304afa968ec3737850e228c54` |
| cardview-1.0.0.aar | `1193c04c22a3d6b5946dae9f4e8c59d6adde6a71b6bd5d87fb99d82dda1afec7` |
| checker-compat-qual-2.5.2.jar | `d7291cebf5e158d169807ae49d4b16ff672986f0c6d803e5f207c40cb61ef982` |
| collection-1.1.0.jar | `632a0e5407461de774409352940e292a291037724207a787820c77daf7d33b72` |
| commons-codec-1.17.1.jar | `f9f6cb103f2ddc3c99a9d80ada2ae7bf0685111fd6bffccb72033d1da4e6ff23` |
| commons-compress-1.27.1.jar | `293d80f54b536b74095dcd7ea3cf0a29bbfc3402519281332495f4420d370d16` |
| commons-io-2.16.1.jar | `f41f7baacd716896447ace9758621f62c1c6b0a91d89acee488da26fc477c84f` |
| concurrent-futures-1.0.0.jar | `5595a40e278a7b39fa78a09490e3d7f3faa95c7b01447148bd38b5ade0605c35` |
| constraintlayout-2.0.1.aar | `ec15b5d4a2eff07888bc1499ce2e2c6efe24c0ed60cc57b08c9dc4b6fd3c2189` |
| constraintlayout-solver-2.0.1.jar | `b23732edbb3511d937fea1ffef047b0e6c001b50c1921f0d959fc384d706ec6a` |
| coordinatorlayout-1.1.0.aar | `44a9e30abf56af1025c52a0af506fee9c4131aa55efda52f9fd9451211c5e8cb` |
| core-0.33.0.aar | `3b75913f35ad76784ba9f7327b4c8c8462d538004008522e633193866457373b` |
| core-1.8.0.aar | `48c64a15ec3eb11bfb33339e5ceb70ec7f821bd2dfa2eb8675ebd5353317e792` |
| core-common-2.1.0.jar | `fe1237bf029d063e7f29fe39aeaf73ef74c8b0a3658486fc29d3c54326653889` |
| core-ktx-1.8.0.aar | `1790bb9b0b3efe6a27fb1ba3a3530b0b9aa6654e58bf8a9ef783f767e50d31b4` |
| core-runtime-2.1.0.aar | `dd77615bd3dd275afb11b62df25bae46b10b4a117cd37943af45bdcbf8755852` |
| core-splashscreen-1.0.1.aar | `25c813ae7795c99dd20628527043f8d0425eb2e826e6c42cb77acbb6c01dde68` |
| cursoradapter-1.0.0.aar | `a81c8fe78815fa47df5b749deb52727ad11f9397da58b16017f4eb2c11e28564` |
| customview-1.1.0.aar | `01f76ab043770a97b054046f9815717b82ce0355c02967d16c61981359dc189a` |
| documentfile-1.0.0.aar | `865a061ef2fad16522f8433536b8d47208c46ff7c7745197dfa1eeb481869487` |
| drawerlayout-1.1.1.aar | `2c5f0dca378eb78ca2c4403f9889c77daa3059302260f26a07fe9f63c08926fe` |
| dynamicanimation-1.0.0.aar | `ce005162c229bf308d2d5b12fb6cad0874069cbbeaccee63a8193bd08d40de04` |
| emoji2-1.2.0.aar | `f31a06c150ecb03073f55a6f7b0b74a240a6a8d727c14ce76726d020570dfa8c` |
| emoji2-views-helper-1.2.0.aar | `7ffa4d464d9db259fca0cdb50fbd4ab63d6872bcda59468b9f7555504c7d5ac4` |
| error_prone_annotations-2.48.0.jar | `b49c5c958316ed67a09c699dda9aa749caf434d51d863dea599ef36a49b9c855` |
| exifinterface-1.3.7.aar | `0e8f1832266c5b0667ad3d3b1098e624e49a09075493a014a7e88af01fd30ad3` |
| failureaccess-1.0.1.jar | `a171ee4c734dd2da837e4b16be9df4661afab72a41adaf31eb84dfdaf936ca26` |
| fastutil-8.5.8.jar | `4d9fc5785681f7e3620c281de02539511b054f99376975a42b7222a2d63a4858` |
| fragment-1.3.6.aar | `12f0831b4f08092d5dda272c1923c11a022ff20ceffed3e801751e21bb8d1c1e` |
| gson-2.14.0.jar | `2cbd119bf1961c28788310963dc80ba65f58cdeec1dd139c8bdb1240faa2c36f` |
| guava-27.0.1-android.jar | `caf0955aed29a1e6d149f85cfb625a89161b5cf88e0e246552b7ffa358204e28` |
| interpolator-1.0.0.aar | `33193135a64fe21fa2c35eec6688f1a76e512606c0fc83dc1b689e37add7732a` |
| j2objc-annotations-1.1.jar | `2994a7eb78f2710bd3d3bfb639b2c94e219cedac0d4d084d516e78c16dddecf6` |
| jcip-annotations-1.0-1.jar | `4fccff8382aafc589962c4edb262f6aa595e34f1e11e61057d1c6a96e8fc7323` |
| jna-5.14.0.jar | `34ed1e1f27fa896bca50dbc4e99cf3732967cec387a7a0d5e3486c09673fe8c6` |
| jsr305-3.0.2.jar | `766ad2a0783f2687962c8ad74ceecc38a28b9f72a2d085ee438b7813e928d0c7` |
| kotlin-reflect-2.2.0.jar | `230d91c2e410e3cfca3a4dc73d255455f62ff52aac091a33397a6e30bde91bf7` |
| kotlin-stdlib-2.2.0.jar | `65d12d85a3b865c160db9147851712a64b10dadd68b22eea22a95bf8a8670dca` |
| kotlin-stdlib-jdk7-2.2.0.jar | `0d10bc0d42b8605f23629a3f31ea27c19cdbca9dcdf4f53f6d22cd6366836d18` |
| kotlin-stdlib-jdk8-2.2.0.jar | `adc16648dbbcf35b0d10e7ec301c35d746d1c2fe460c606aba59f12b117cf9b0` |
| kotlinx-coroutines-android-1.6.1.jar | `961ebde8138779a299430ca325a86e28c490527a87ba518362fa45c44c7e7e95` |
| kotlinx-coroutines-core-jvm-1.6.1.jar | `3a93ffd052844643c0fef950ae5578db47cccbe9e7176d681333182e232bb0f1` |
| legacy-support-core-utils-1.0.0.aar | `a7edcf01d5b52b3034073027bc4775b78a4764bb6202bb91d61c829add8dd1c7` |
| lifecycle-common-2.5.0.jar | `20ad1520f625cf455e6afd7290988306d3a9886efa993e0860fbabf4bb3f7bda` |
| lifecycle-extensions-2.2.0.aar | `648c8de1d10b025d524a2e46ac994fc3f6bf186826c09ec1a62d250bf1b877ae` |
| lifecycle-livedata-2.2.0.aar | `d83af94860aa9f64cbdc51f40796a7cf55b116f0e6efd752e845c0104c8b16f6` |
| lifecycle-livedata-core-2.5.0.aar | `7c1b363ce201c4ca6ae32681411c5563ce85fa8e09bcf9e4da56658df470f992` |
| lifecycle-process-2.4.1.aar | `db649b3efa24e31052145310b002db91da346b3f89c093ec38c3046db45e794e` |
| lifecycle-runtime-2.5.0.aar | `acf3c0dc5221a2fc6ef2d703a9fe4504f171b94bd8439cb67aa3dd6775439723` |
| lifecycle-service-2.2.0.aar | `ca2801ffc069555afed8eddd2292130f436956452bc8bbad30fb56f8e4e382a0` |
| lifecycle-viewmodel-2.5.0.aar | `4de079355d06dbe9e9e061b906ef94169ad9763c4df7ab81445b3ad7d51dfce0` |
| lifecycle-viewmodel-savedstate-2.5.0.aar | `b6a0797ce98b851655c44c1f0025cb42327de479273ae0af0b7e3227561415ae` |
| lingua-1.2.2.jar | `e509ad71a011429914b27ec44428f4ef70fad14450daec45e2cf6aef392f953f` |
| listenablefuture-9999.0-empty-to-avoid-conflict-with-guava.jar | `b372a037d4230aa57fbeffdef30fd6123f9c0c2db85d0aced00c91b974f33f99` |
| loader-1.0.0.aar | `11f735cb3b55c458d470bed9e25254375b518b4b1bad6926783a7026db0f5025` |
| localbroadcastmanager-1.0.0.aar | `e71c328ceef5c4a7d76f2d86df1b65d65fe2acf868b1a4efd84a3f34336186d8` |
| material-1.9.0.aar | `6cc2359979269e4d9eddce7d84682d2bb06a35a14edce806bf0da6e8d4d31806` |
| moshi-1.13.0.jar | `bd004dd9ba175e603ad44420bf605250291b9b7bc6b9d9e916f5741ac8663307` |
| moshi-kotlin-1.13.0.jar | `a4967678345569919986c0d71ad59ae615745f708ae19fce30ba1e2bcb7f60cd` |
| nimbus-jose-jwt-5.1.jar | `13634d712af60ef1315d980b0b3cfaab2a375ab1451200771e5c44b4ef2b3daf` |
| okio-jvm-2.10.0.jar | `a27f091d34aa452e37227e2cfa85809f29012a8ef2501a9b5a125a978e4fcbc1` |
| onnxruntime-android-1.30.0.aar | `e7fb945e402205f6db858d65bb78d2bdb0812317b383976c9e3bceb4862c73f1` |
| onnxruntime-extensions-android-0.13.0.aar | `cb98c6fbeac1a9707228c4b76cfbb395b4dc4d310900aefaa672561d17fd6d9d` |
| preference-1.1.0-alpha02.aar | `db171b5d47e3a33851749f1b4d3439b9b5e28249e2252f81c3e7c470a6b44bbd` |
| print-1.0.0.aar | `1d5c7f3135a1bba661fc373fd72e11eb0a4adbb3396787826dd8e4190d5d9edd` |
| protobuf-javalite-4.33.5.jar | `ece36ddd43e05288257566417a6225fbda08b01ecdc81be1ff9627803c87b22f` |
| reactive-streams-1.0.0.jar | `ef867702a614b96eb6c64fb65a8f5e14bdfcabbc1ae056f78a1643f7b79ca0eb` |
| recyclerview-1.1.0.aar | `f0d2b5a67d0a91ee1b1c73ef2b636a81f3563925ddd15a1d4e1c41ec28de7a4f` |
| resourceinspection-annotation-1.0.1.jar | `8cff870ec6fb31db48a52f4a792335b4bf8de07e03bd37823181526433ccd5cb` |
| room-common-2.2.5.jar | `2b130dd4a1d3d91b6701ed33096d389f01c4fc1197a7acd6b91724ddc5acfc06` |
| room-guava-2.1.0.aar | `2aece3e5e28e8e4b16ab6e8f1ec0c8dc2c5bdfae93f3fb9cb75f723c6d927538` |
| room-runtime-2.2.5.aar | `24a5549b796e43e337513d2908adac67f45350d9a90bca7e2e6120692140bb14` |
| room-rxjava2-2.1.0.aar | `277b100463646a8969c6e863618c99817d53de678868c05f5bd16c5cfa622581` |
| rxjava-2.0.6.jar | `39799db09efc9545863b5fa7624c8ca932d8736d76df5e05707e5e7854ce52c6` |
| savedstate-1.2.0.aar | `2de528d6898e95ef020d22d9ffdf9d1f77cbdd93f92d39dfaa5d5c43b0c311c8` |
| silero-2.0.10.aar | `176341df367f12b5860d8e53f4ddbcd014bf2acd57ec26a43b0eb31a2913dbfb` |
| slf4j-api-2.0.17.jar | `7b751d952061954d5abfed7181c1f645d336091b679891591d63329c622eb832` |
| sqlite-2.1.0.aar | `8341ff092d6060d62a07227f29237155fff36fb16f96c95fbd9a884e375db912` |
| sqlite-framework-2.1.0.aar | `8673737fdb2efbad91aeaeed1927ebb29212d36a867d93b9639c8069019f8a1e` |
| startup-runtime-1.1.1.aar | `e0a6329a371262fe4c450372b70fdaf33b769ef6917094723787cfce896b1dd3` |
| tokenizer-native-0.33.0.aar | `96323723393137bab14c088849dc0c8415ccef65c8e27bfda8cde98a4d903d7c` |
| tokenizers-0.33.0.jar | `4ac75d5d82e277bd7a0a0b6f34b4a6c8b659b64fd900995d1128f2272c9de25b` |
| tracing-1.0.0.aar | `07b8b6139665b884a162eccf97891ca50f7f56831233bf25168ae04f7b568612` |
| transition-1.2.0.aar | `a1e059b3bc0b43a58dec0efecdcaa89c82d2bca552ea5bacf6656c46e853157e` |
| vectordrawable-1.1.0.aar | `46fd633ac01b49b7fcabc263bf098c5a8b9e9a69774d234edcca04fb02df8e26` |
| vectordrawable-animated-1.1.0.aar | `76da2c502371d9c38054df5e2b248d00da87809ed058f3363eae87ce5e2403f8` |
| versionedparcelable-1.1.1.aar | `57e8d93260d18d5b9007c9eed3c64ad159de90c8609ebfc74a347cbd514535a4` |
| viewpager-1.0.0.aar | `147af4e14a1984010d8f155e5e19d781f03c1d70dfed02a8e0d18428b8fc8682` |
| viewpager2-1.0.0.aar | `e95c0031d4cc247cd48196c6287e58d2cee54d9c79b85afea7c90920330275af` |
| work-runtime-2.7.1.aar | `757f9fcbf67f38be80c3026af907bcf15559f83bb0e35cc21d4178831970075b` |
