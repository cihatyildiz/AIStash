# Contributing to AIStash

Thanks for helping. You need macOS 14+ and Xcode 15+.

```bash
git clone https://github.com/cihatyildiz/AIStash.git
cd AIStash
swift test                 # unit tests
open AIStash.xcodeproj     # run the app with Cmd+R
```

## Workflow

1. Pick an issue, or open one before starting larger work.
2. Fork and branch: `git checkout -b feature/my-change`.
3. Keep files focused and follow the existing naming.
4. Add tests for changes to models, view models or services.
5. Open a pull request that says what changed and why.

Running the app uses your real library. Save a copy with **File > Save Library As…** before testing changes to persistence or import.
