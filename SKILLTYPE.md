<img src="assets/skilltype-header.svg" alt="UtterDraft · From spoken thought to usable text" width="960" />

# UtterDraft

I wanted the speed of a voice note and the control of a text editor. With UtterDraft, I can say a quick update, fix a misheard name or number, and send the text without asking someone to replay a recording.

[See the iPhone demo](#iphone-demo) · [Explore the tech stack](#tech-stack) · [Read the Mac design decision](#design-decision-never-paste-into-the-wrong-field)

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

I took these screenshots in the iPhone 17 Pro Simulator. Tap **Start dictation** on Home to see the language picker and recording controls. The screenshots show the interface; they don’t verify recording or transcription.

### How it works

Record a short take, read back what the app heard, and fix anything it got wrong. Then copy it, share it, or come back to it in History.

<table>
<tr>
<td width="33%"><a href="https://github.com/Eern10/skilltype/tree/main/Sources"><img src="assets/source-card-macos.svg" width="310" alt="Browse Mac source code" /></a></td>
<td width="33%"><a href="https://github.com/Eern10/skilltype/tree/ios-mvp/iOS/Sources"><img src="assets/source-card-ios.svg" width="310" alt="Browse iPhone source code" /></a></td>
<td width="33%"><a href="https://github.com/Eern10/skilltype/tree/android-mvp/Android/app/src/main"><img src="assets/source-card-android.svg" width="310" alt="Browse Android source code" /></a></td>
</tr>
</table>

| Platform source | What’s built | Still to verify |
| --- | --- | --- |
| [Mac app](https://github.com/Eern10/skilltype/tree/main/Sources) | Local dictation, editable history, phrase replacements, and checked insertion into supported editors. [Mac AI review: design and tests](https://github.com/Eern10/skilltype/pull/3) (draft PR) | More field-switch and speech-accuracy testing in everyday use |
| [iPhone app](https://github.com/Eern10/skilltype/tree/ios-mvp/iOS/Sources) | Recording, playback, transcript review and sharing; a separate typing keyboard | Dictation and keyboard on a physical iPhone |
| [Android app](https://github.com/Eern10/skilltype/tree/android-mvp/Android/app/src/main) | In-app dictation, local transcript history, and separate saved lists for tools | Offline speech across languages on physical phones |

## Inside Mac transcript review

[<img src="assets/mac-transcript-flow.svg" width="800" alt="Mac transcript review: Whisper transcribes, Dictionary entries inform local Qwen suggestions, and the user decides whether to apply them." />](https://github.com/Eern10/skilltype/pull/3)

[Read the draft implementation and tests](https://github.com/Eern10/skilltype/pull/3) · [See the local setup guide](https://github.com/Eern10/skilltype/blob/feature/local-transcript-review/docs/transcript-review.md)

## Tech stack

| Layer | Technologies | What they do |
| --- | --- | --- |
| Mac | ![macOS](https://img.shields.io/badge/macOS-233B37?style=flat-square&logo=apple&logoColor=white) ![Swift / SwiftUI](https://img.shields.io/badge/Swift%20%2F%20SwiftUI-B23E26?style=flat-square&logo=swift&logoColor=white) ![whisper.cpp](https://img.shields.io/badge/whisper.cpp-146547?style=flat-square) ![CMake](https://img.shields.io/badge/CMake-23568C?style=flat-square&logo=cmake&logoColor=white) | Native UI with AppKit integration; bundled Whisper Base model for local speech recognition. |
| Mac · Local AI review | ![Python](https://img.shields.io/badge/Python-306998?style=flat-square&logo=python&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-146547?style=flat-square&logo=langgraph&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-252525?style=flat-square&logo=ollama&logoColor=white) ![Qwen2.5 1.5B](https://img.shields.io/badge/Qwen2.5%201.5B-5941AE?style=flat-square&logo=qwen&logoColor=white) ![Dictionary RAG](https://img.shields.io/badge/Dictionary%20RAG-225C68?style=flat-square) | Python runs the LangGraph workflow. It retrieves relevant entries from the approved Dictionary (lexical RAG) and sends the transcript text to Qwen2.5 1.5B through local Ollama. |
| iPhone | ![iOS](https://img.shields.io/badge/iOS-233B37?style=flat-square&logo=apple&logoColor=white) ![Swift / SwiftUI](https://img.shields.io/badge/Swift%20%2F%20SwiftUI-B23E26?style=flat-square&logo=swift&logoColor=white) ![Xcode](https://img.shields.io/badge/Xcode-155EA6?style=flat-square&logo=xcode&logoColor=white) | AVFoundation for recording and playback; Apple Speech for on-device dictation; UIKit for the typing keyboard. |
| Android | ![Android SDK](https://img.shields.io/badge/Android%20SDK-146547?style=flat-square&logo=android&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-6538C8?style=flat-square&logo=kotlin&logoColor=white) ![Gradle](https://img.shields.io/badge/Gradle-164852?style=flat-square&logo=gradle&logoColor=white) | Native Android Views and SpeechRecognizer; SharedPreferences for local storage. |
| Backend prototype | ![Node.js](https://img.shields.io/badge/Node.js-2D6533?style=flat-square&logo=nodedotjs&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-155B83?style=flat-square&logo=sqlite&logoColor=white) | Optional speech and billing gateway in the source. This is not a claim of a live deployment or live payments. |

On Mac, I kept speech recognition and AI review separate. Whisper handles the audio. The review only gets the transcript text and relevant approved spellings, not the audio or other drafts in History. It checks the suggestion and shows a preview. The original stays put unless I accept it.

## Design decision: Never paste into the wrong field

<img src="assets/safe-insertion.svg" alt="Safe insertion on Mac: same field means insert; a changed field means keep the draft in History." width="960" />

If I switch from a ticket editor to a chat while I’m dictating, the draft still belongs to the ticket. UtterDraft checks the original field before pasting. If the field has changed, I can find the draft in History and paste it myself.

I keep the original recognition available too. If the cleaned-up draft gets a name, deadline, or SIP code wrong, I want to see what the recognizer heard before I decide what to keep.

> **Where it stands:** The source is public so you can read the code. Test builds and user recordings aren’t public, and there’s no App Store or Google Play release linked here.

[← Back to Shreyam’s profile](https://github.com/Eern10)
