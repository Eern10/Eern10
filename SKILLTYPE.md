<img src="assets/skilltype-header.svg" alt="SkillType · Speak. Edit. Make it yours." width="960" />

# SkillType

Voice notes are fast to capture and slow to untangle. I’m building SkillType to turn them into editable text without making you retype a whole thought.

## The workflow

1. **Record.** Start a take and speak naturally.
2. **Review.** Check the transcript before copying, sharing, or inserting it.
3. **Reuse.** Open saved drafts or notes when you need them again.

## What’s built

| Platform | Build scope | What still needs testing |
| --- | --- | --- |
| macOS | Local dictation, editable transcript history, phrase replacements, and reviewed insertion into supported editors | More real-world accuracy and insertion checks |
| iPhone | Native recording, playback, transcript review and sharing; a separate typing keyboard | Physical-device dictation and keyboard testing |
| Android | In-app dictation, local history, saved tool entries, and per-entry deletion | Offline speech recognition on physical phones across languages |

## One design decision I’d keep

If the active text field changes while you’re dictating on Mac, inserting into the wrong window is worse than an extra click. SkillType checks the destination before inserting and keeps the transcript available for manual reuse if insertion isn’t safe.

## Status

SkillType is in development. This case study is public; app source, test builds, and user recordings are not. There’s no App Store or Google Play release linked here.
