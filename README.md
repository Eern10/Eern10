# Shreyam Koner

**Network engineer · Product development · Kolkata, India**

I work on network reliability and build software projects around the same idea: make systems predictable, give people control, and make failures understandable.

[Selected work](#selected-work) · [Engineering notes](#engineering-notes) · [Technology](#technology) · [LinkedIn](https://www.linkedin.com/in/shreyam-koner-50b997192)

## Selected work

### 01 / [RelayForge](https://github.com/Eern10/RelayForge)

**Workflow automation with human authorization and recoverable execution.**

[<img src="https://raw.githubusercontent.com/Eern10/RelayForge/main/docs/media/workshop-approval.png" width="960" alt="RelayForge editor showing a workflow paused for human authorization in an isolated test." />](https://github.com/Eern10/RelayForge/blob/main/docs/media/workflow-editor.webm)

An editable workflow graph, worker-level failover, Gmail integration and an audit trail for approved actions. The local prototype has 111 passing automated tests and a verified Gmail pilot. Cloud deployment remains in preparation.

[Source & demos](https://github.com/Eern10/RelayForge) · [Architecture](https://github.com/Eern10/RelayForge#system-architecture) · [Test evidence](https://github.com/Eern10/RelayForge/blob/main/docs/portfolio-evidence.md) · [Figma design](https://www.figma.com/design/i9A7YGaYyhaxc94fwROtX9?node-id=11-231)

### 02 / [UtterDraft](https://github.com/Eern10/Utterdraft)

**Voice drafts that stay under your control.**

A Mac-first dictation workspace with offline speech recognition and safe insertion, alongside iPhone and Android prototypes. Local transcript review uses a dictionary and proposed edits rather than silently replacing your text.

[Case study & demos](SKILLTYPE.md) · [Architecture](https://github.com/Eern10/Utterdraft/blob/main/docs/architecture/README.md)

<table>
<tr>
<td width="33%"><a href="https://github.com/Eern10/Utterdraft/tree/main/Sources"><img src="assets/source-card-macos.svg" width="310" alt="Browse Mac source code" /></a></td>
<td width="33%"><a href="https://github.com/Eern10/Utterdraft/tree/ios-mvp/iOS/Sources"><img src="assets/source-card-ios.svg" width="310" alt="Browse iPhone source code" /></a></td>
<td width="33%"><a href="https://github.com/Eern10/Utterdraft/tree/android-mvp/Android/app/src/main"><img src="assets/source-card-android.svg" width="310" alt="Browse Android source code" /></a></td>
</tr>
</table>

## Engineering notes

**RelayForge — what happens when a provider accepts a request but the response disappears?**  
The outbox records the attempt before making the external request. Uncertain outcomes need reconciliation instead of a blind resend. [Read the engineering review](https://github.com/Eern10/RelayForge/blob/main/docs/engineering-review.md).

**UtterDraft — what happens if you switch windows during dictation?**  
The Mac client checks the target again before inserting text. If the target changed, it saves the draft in History. [Read the design decision](SKILLTYPE.md#design-decision-never-paste-into-the-wrong-field).

## Technology

| Area | Tools and technologies used |
| :--- | :--- |
| Web and systems | ![JavaScript, Node.js, HTML, CSS, PostgreSQL, SQLite](https://skillicons.dev/icons?i=js,nodejs,html,css,postgres,sqlite&theme=light&perline=6) |
| Native and local inference | ![Swift, Kotlin, Python, Apple](https://skillicons.dev/icons?i=swift,kotlin,python,apple&theme=light&perline=6) |
| Design and engineering | ![Figma, Git, GitHub, VS Code, Docker](https://skillicons.dev/icons?i=figma,git,github,vscode,docker&theme=light&perline=6) |

Other project technologies: SwiftUI, whisper.cpp, Ollama, LangChain, LangGraph, RAG, OAuth, Playwright and REST APIs. AWS and Kubernetes configurations are prepared, not a live production deployment.

[RelayForge technology details](https://github.com/Eern10/RelayForge#tech-stack) · [UtterDraft technology details](SKILLTYPE.md#tech-stack)

---

I value reproducible tests, readable code, and documenting the limits as well as the working features. These are evolving projects, including AI-assisted development; their repositories contain the implementation, design assets, and verification evidence.
