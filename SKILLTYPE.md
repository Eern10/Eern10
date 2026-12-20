<img src="assets/skilltype-header.svg" alt="UtterDraft · From spoken thought to usable text" width="960" />

# UtterDraft

Voice notes are quick to capture and slow to untangle. UtterDraft turns spoken thoughts into drafts you can inspect, correct and use again.

<img src="assets/skilltype-studio.svg" alt="Illustrated recording and transcript-review workflow with a sample handover" width="960" />

*Product illustration with a sample transcript, not a screenshot.*

## iPhone demo

<table>
<tr><th>Home</th><th>Dictation</th></tr>
<tr>
<td><img src="assets/utterdraft-home.jpg" alt="UtterDraft iPhone Home with Start dictation, Quick tools and the four bottom tabs" width="270" /></td>
<td><img src="assets/dictation.jpg" alt="UtterDraft iPhone Dictation screen with speech language picker and Record button" width="270" /></td>
</tr>
</table>

Captured from the running app in the iPhone 17 Pro Simulator. **Home → Start dictation** opens the language picker and recording controls. No recording or transcription was tested for these screenshots.

### How it works

**Record** a short take → **Review** and edit the transcript → **Reuse** it from History, or copy and share.

<img src="assets/skilltype-platforms.svg" alt="Three native builds: macOS, iPhone, and Android" width="960" />

| Platform source | What’s built | Still to verify |
| --- | --- | --- |
| [Mac app](https://github.com/Eern10/skilltype/tree/main/Sources) | Local dictation, editable history, phrase replacements, and checked insertion into supported editors | More field-switch and speech-accuracy testing in everyday use |
| [iPhone app](https://github.com/Eern10/skilltype/tree/ios-mvp/iOS/Sources) | Recording, playback, transcript review and sharing; a separate typing keyboard | Dictation and keyboard on a physical iPhone |
| [Android app](https://github.com/Eern10/skilltype/tree/android-mvp/Android/app/src/main) | In-app dictation, local transcript history, and separate saved lists for tools | Offline speech across languages on physical phones |

### Why the original matters

Recognition can get a name, deadline or technical code wrong. The Mac workflow lets you compare with the original recognition. It also checks that the intended field is still active before inserting text, so a window switch doesn’t send the transcript somewhere unintended.

> **Development preview.** This case study is public; the source links require access to the private repo. Test builds and user recordings are not public. This page doesn’t link to an App Store or Google Play release.

[← Back to Shreyam’s profile](https://github.com/Eern10)
