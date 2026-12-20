<img src="assets/portfolio-masthead.svg" alt="Shreyam Koner, developer in Kolkata. An audio waveform turns into an editable draft." width="960" />

# Shreyam Koner

I build native apps that turn messy input into something you can use. In network operations, I learned why that matters: a handover is only useful if the next person can find the exact error and knows what to do next.

[Selected work](#selected-work) · [Engineering notes](#engineering-notes) · [Tech stack](#utterdraft-tech-stack)

## Selected work

### [UtterDraft](SKILLTYPE.md) · A voice workspace

**Say it. Review it. Use it.** Record a thought, fix what speech recognition got wrong, and keep the draft for later. Mac dictation can run offline. There are separate native iPhone and Android builds.

**[See the iPhone demo →](SKILLTYPE.md#iphone-demo)** &nbsp; · &nbsp; [Read the case study](SKILLTYPE.md)

**Browse source:** [iPhone app](https://github.com/Eern10/skilltype/tree/ios-mvp/iOS/Sources) · [Mac app](https://github.com/Eern10/skilltype/tree/main/Sources) · [Android app](https://github.com/Eern10/skilltype/tree/android-mvp/Android/app/src/main)

*Source links require access to the private repository.*

## Engineering notes

### What if you switch windows mid-dictation?

[<img src="assets/safe-insertion.svg" alt="UtterDraft inserts the draft only if the text field still matches. If it changed, the draft stays in History." width="960" />](SKILLTYPE.md#design-decision-never-paste-into-the-wrong-field)

On Mac, UtterDraft checks the active field before it pastes. If you’ve switched to a different field, it keeps your draft in History instead of dropping it into the wrong app. [Read the design decision](SKILLTYPE.md#design-decision-never-paste-into-the-wrong-field).

## UtterDraft tech stack

![Swift / SwiftUI](https://img.shields.io/badge/Swift%20%2F%20SwiftUI-B23E26?style=flat-square&logo=swift&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-6538C8?style=flat-square&logo=kotlin&logoColor=white) ![Android SDK](https://img.shields.io/badge/Android%20SDK-146547?style=flat-square&logo=android&logoColor=white) ![whisper.cpp](https://img.shields.io/badge/whisper.cpp-146547?style=flat-square) ![Node.js](https://img.shields.io/badge/Node.js-2D6533?style=flat-square&logo=nodedotjs&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-155B83?style=flat-square&logo=sqlite&logoColor=white)

[See what each technology does →](SKILLTYPE.md#tech-stack)
