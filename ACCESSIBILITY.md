# Accessibility

whuppi publishes Dart and Flutter packages. None of them draws widgets of its own today. A person meets our work in the app that a developer builds with a package, in the documentation, and in the example app that some packages include.

## What we treat as a bug

An accessibility barrier in our documentation or in an example app is a bug, and we fix it like any other bug. For example: an image with no text alternative, a table with no header row, information that only a colour shows, or an example screen that a screen reader cannot use.

If a package's API blocks an accessible design in the app that uses it, that is a bug in the package too.

When a package opens a screen of the operating system, for example a file picker, that screen and its accessibility belong to the operating system.

## Known gaps

- No accessibility checks run in CI.
- No example app has accessibility tests yet.

## Reporting a barrier

Open an issue in the package's repository and include:

- the package and its version
- the platform and its version
- the assistive technology you use and its version, for example VoiceOver or TalkBack
- what you did, what you expected, and what happened

## When this page changes

When a package starts to draw its own widgets, it gets an `ACCESSIBILITY.md` of its own. That page says what its widgets announce to a screen reader and how that is tested.
