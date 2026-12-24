---
name: swift-conventions
description: Swift conventions, default verification command and review hazards for this workflow. Use when writing, changing or reviewing Swift code (a project with a Package.swift or an Xcode project).
---

# Swift Conventions

These rules apply to any Swift work in this workflow. The coder follows "Writing Code", "Documentation" and "Verification"; the reviewer checks changes against "Writing Code" and "Review Hazards", reports departures from "Documentation" as minor suggestions, and sets up probes as "Probes" describes.

## Writing Code
- **Error types:** In library targets, throw specific error types (enums conforming to `Error`). In application targets, general `any Error` handling at the top level is fine.
- **No force operations outside tests:** In non-test code, do not use force unwrap (`!`), `try!`, `as!`, or implicitly unwrapped optionals. Use `guard let`/`if let`, `try` with `do`/`catch`, and `as?`, or propagate the error with `throws`.
- **No unsafe constructs:** Do not use `Unsafe*Pointer` types, `withUnsafe*` functions, `unsafeBitCast`, `unowned(unsafe)`, `nonisolated(unsafe)`, or `@unchecked Sendable` unless the brief states that the user has explicitly allowed it for this task. If the task seems to need one, stop and report it as a blocker with the reason.
- **Formatting:** Formatting is required. Use the formatter the project configures (for example a `.swiftformat` file means SwiftFormat). If it configures none, run `swift format format --in-place --recursive Sources Tests`. Format after making changes and before verification, even when the brief supplies its own verification command.

## Documentation
Apply the `doc-writing` skill to doc comments too, for readability. This is the Swift format:
- Use `///` on public declarations. Start with a one-sentence summary, then a blank `///` line before any further detail.
- Add `- Parameters:`, `- Returns:` and `- Throws:` only where they say something the signature does not. Always document what a throwing function throws and when.
- Refer to other symbols with double backticks (for example ``` ``Parser/parse(_:)`` ```) so that DocC links them.

## Verification
Use the verification command from the brief when it gives one. If the brief gives none, or says to use the toolchain default, then for a Swift package (a `Package.swift` at the root), run this and fix any failures before reporting completion:

```
swift format lint --strict --recursive Sources Tests && swift build && swift test
```

Adjust the paths if the package does not use the standard `Sources` and `Tests` layout.

For an Xcode project without a `Package.swift`, the build and test command depends on the scheme and destination. Use the one the project documents, and if there is none, say so in your report instead of guessing.

## Review Hazards
When reviewing Swift changes, check for:
1. **Crashes in library code:** Force unwrap, `try!`, `as!`, `fatalError`, `precondition`, unchecked array indexing, and arithmetic that can overflow or divide by zero (both trap at runtime).
2. **Trapping or lossy numeric conversions:** `Int(x)`-style conversions that trap when the value is out of range or not finite, and `truncatingIfNeeded` conversions that silently drop bits; prefer `init(exactly:)` or `init(clamping:)`.
3. **Concurrency:** Blocking calls (semaphores, `Thread.sleep`, synchronous I/O) in async code or on the main actor, a lock held across an `await`, and mutable state shared across tasks without actor isolation.
4. **Retain cycles:** Stored or escaping closures that capture `self` strongly, delegate properties that are not `weak`, and `unowned` references that can outlive their target.
5. **Unjustified unsafe constructs:** Any unsafe construct from the list above without a comment explaining why it is sound.
6. **Silenced diagnostics:** `// swiftlint:disable`, `// swift-format-ignore`, `@preconcurrency`, or `@unchecked Sendable` added only to make the build or linter pass.

## Probes
A probe is a throwaway program the reviewer writes to see what the code does at runtime. For Swift:
- Create a separate package in a directory outside the repository, with one executable target.
- In its `Package.swift`, depend on the package under review by absolute path, `.package(path: "<absolute path>")`, and add the product to the executable target's dependencies.
- Import the module in `Sources/<target>/main.swift`, print the results, and run it with `swift run`.
