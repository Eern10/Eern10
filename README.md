<img src="assets/portfolio-masthead.svg" alt="Shreyam Koner, developer in Kolkata. An audio waveform turns into an editable draft." width="960" />

# Shreyam Koner

Hey, I’m Shreyam. I work in network operations in Kolkata, and I build apps. At work, a handover needs to tell the next person what went wrong and what to check next. A small detail like **SIP 480** is easy to miss in a voice note and useful when you’re troubleshooting.

[Selected work](#selected-work) · [Engineering notes](#engineering-notes) · [Tech stack](#utterdraft-tech-stack)

## Selected work

### [UtterDraft](SKILLTYPE.md) · A voice workspace

I built UtterDraft for the times it’s quicker to speak than type, but I still want to check the wording before I send anything. I started with the Mac app, where dictation can run offline, then built separate versions for iPhone and Android.

**[See the iPhone demo →](SKILLTYPE.md#iphone-demo)** &nbsp; · &nbsp; [Read the case study](SKILLTYPE.md)

**Browse source:** [iPhone app](https://github.com/Eern10/skilltype/tree/ios-mvp/iOS/Sources) · [Mac app](https://github.com/Eern10/skilltype/tree/main/Sources) · [Android app](https://github.com/Eern10/skilltype/tree/android-mvp/Android/app/src/main)

<table>
<tr>
<td width="33%"><a href="https://github.com/Eern10/skilltype/tree/main/Sources"><img src="assets/source-card-macos.svg" width="310" alt="Browse Mac source code" /></a></td>
<td width="33%"><a href="https://github.com/Eern10/skilltype/tree/ios-mvp/iOS/Sources"><img src="assets/source-card-ios.svg" width="310" alt="Browse iPhone source code" /></a></td>
<td width="33%"><a href="https://github.com/Eern10/skilltype/tree/android-mvp/Android/app/src/main"><img src="assets/source-card-android.svg" width="310" alt="Browse Android source code" /></a></td>
</tr>
</table>

## Engineering notes

### What if you switch windows mid-dictation?

[<img src="assets/safe-insertion.svg" alt="UtterDraft inserts the draft only if the text field still matches. If it changed, the draft stays in History." width="960" />](SKILLTYPE.md#design-decision-never-paste-into-the-wrong-field)

Say I dictate a ticket update, then switch to chat before it’s ready. I don’t want that update pasted into chat. On Mac, UtterDraft checks the field again and saves the draft in History if I’ve moved away. [Read the design decision](SKILLTYPE.md#design-decision-never-paste-into-the-wrong-field).

## UtterDraft tech stack

![Swift / SwiftUI](https://img.shields.io/badge/Swift%20%2F%20SwiftUI-B23E26?style=flat-square&logo=swift&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-6538C8?style=flat-square&logo=kotlin&logoColor=white) ![Android SDK](https://img.shields.io/badge/Android%20SDK-146547?style=flat-square&logo=android&logoColor=white) ![whisper.cpp](https://img.shields.io/badge/whisper.cpp-146547?style=flat-square) ![Node.js](https://img.shields.io/badge/Node.js-2D6533?style=flat-square&logo=nodedotjs&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-155B83?style=flat-square&logo=sqlite&logoColor=white)

**Local AI review on Mac**

[<img src="assets/mac-transcript-flow.svg" width="800" alt="Mac transcript review: Whisper transcribes, Dictionary entries inform local Qwen suggestions, and the user decides whether to apply them." />](https://github.com/Eern10/skilltype/pull/3)

![Python](https://img.shields.io/badge/Python-306998?style=flat-square&logo=python&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-146547?style=flat-square&logo=langgraph&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-252525?style=flat-square&logo=ollama&logoColor=white) ![Qwen2.5 1.5B](https://img.shields.io/badge/Qwen2.5%201.5B-5941AE?style=flat-square&logo=qwen&logoColor=white) ![Dictionary RAG](https://img.shields.io/badge/Dictionary%20RAG-225C68?style=flat-square)

Whisper gets the words down. After that, a local LangGraph workflow looks up spellings I’ve approved in the Dictionary and offers a formatting preview. I can take the suggestion or leave my draft as it is.

[Mac AI review: design and tests](https://github.com/Eern10/skilltype/pull/3) (draft pull request).

[See what each technology does →](SKILLTYPE.md#tech-stack)
