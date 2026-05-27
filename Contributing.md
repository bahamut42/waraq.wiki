# Contributing

Waraq welcomes contributions. This page covers how to get
involved.

## Ways to help

You do not need to write code to help:

- **File bugs**: clear repro steps with macOS and Mac model
  details are gold
- **Suggest features**: open a Discussion or Issue with the use
  case you want solved
- **Improve docs**: README, this wiki, the install guide - all
  open to pull requests
- **Translate**: when localization lands, translations will be
  community-sourced
- **Spread the word**: more users means more bug reports means a
  better product

If you do want to write code:

- **Fix existing bugs**: look for issues labeled `good-first-issue`
- **Tackle roadmap items**: see [[Roadmap]] - some items welcome
  contributors, others are scoped for Omar
- **Add Gallery sources**: the integration pattern is well
  established; new free, well-licensed APIs are welcome
- **Add procedural wallpapers**: SwiftUI / Core Graphics drop-in
  replacements, lots of room for creativity

## Development setup

Waraq uses XcodeGen for project file generation, so the
`.xcodeproj` is not checked in - you generate it from `project.yml`.

```bash
git clone https://github.com/bahamut42/waraq.git
cd waraq
brew install xcodegen  # if you do not have it
xcodegen generate
open Waraq.xcodeproj
```

Build in Xcode (Cmd+R) to run.

Run tests with Cmd+U or:

```bash
xcodebuild -project Waraq.xcodeproj -scheme Waraq \
    -destination 'platform=macOS' test
```

The project requires Xcode 26.5 or later (Swift 6.3) and macOS
14 SDK or later.

## Code style

- Swift 6 concurrency (async/await, actors where appropriate)
- SwiftUI for new UI, AppKit only when SwiftUI cannot do it
- View models are injected, not `.shared` singletons (except
  where existing infrastructure requires it)
- Avoid em dashes in user-facing strings
- All source files carry the GPL v3 header (see existing files)

Lint and format before submitting:

```bash
swiftlint --quiet
swiftformat .
```

## Submitting changes

1. Fork the repo
2. Create a branch from `main`
3. Make your changes
4. Run tests, lint, format
5. Commit with a descriptive message
6. Open a pull request against `main`

For larger features, open a Discussion or Issue first to align
on the approach before writing code.

## What not to PR

- Reformatting passes across the whole codebase
- Renaming things just because
- Adding dependencies for things the standard library or Apple
  frameworks can do
- Adding telemetry, analytics, or crash reporting under any
  framing
- Changes to the GPL v3 license file
- Bundle identifier or branding changes

## Code of conduct

Be decent. Bring your skills, not your ego. Disagreement is
welcome; disrespect is not. If a conversation goes off the
rails, the maintainer reserves the right to lock the thread
and move on.

## See also

- [[Roadmap]] - what is being worked on
- [[FAQ]] - common questions about the project
