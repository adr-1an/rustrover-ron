# RON Extended Support for Rust Rover
![Kotlin][Kotlin-badge]
![Build][Build]
[![download-img][Download-badge]][Download-link]

<!-- Plugin description -->
Plugin adds support for Rusty Object Notation files to Rust Rover.

Features included:
 - Code highlighting
 - Color settings where you could customize highlighting to better suit your experience
 - Comment/uncomment line hotkey
 - Code folding
 - Structural braces matching
 - Basic autocompletion for options and extensions
 - Semantic highlighting to differentiate object key and name identifiers
 - Automatic code formatting (such as indentation fixes)
 - Error checkers for dictionaries and objects (key uniqueness and more)

<!-- Plugin description end -->

## Installing this fork

This fork targets RustRover 2026.3.3 and supports the 2026.3 series (`263.*`).
If you use RON LSP, disable it first. Both plugins register the same `RON` language ID and `.ron` file extension.

1. Set `JAVA_HOME` to RustRover’s bundled JDK 25. On macOS, use `Contents/jbr/Contents/Home` inside `RustRover.app`.
2. Run `./gradlew buildPlugin` on macOS or Linux, or `.\gradlew.bat buildPlugin` on Windows.
3. In RustRover, open **Settings → Plugins → ⚙ → Install Plugin from Disk**.
4. Select the ZIP in `build/distributions/` without extracting it.

The [Marketplace listing][Download-link] and [upstream releases](https://github.com/AmonDeShir/rustrover-ron-remix/releases) provide the original plugin.

## Code Generation

To regenerate the RON parser, PSI classes, and lexer in `src/main/gen`, run from the project root:

```bash
./gradlew.bat gen
```

Plugin based on the [IntelliJ Platform Plugin Template][template].

[template]: https://github.com/JetBrains/intellij-platform-plugin-template
[Download-badge]: https://img.shields.io/badge/Get-from_marketplace-vibrantgreen?labelColor=303437
[Download-link]: https://plugins.jetbrains.com/plugin/26307-ron-extended-support-for-rust-rover
[Kotlin-badge]: https://img.shields.io/badge/Made_with-Kotlin-0095D5?logo=kotlin&logoColor=0095D5&labelColor=303437
[Build]: https://github.com/adr-1an/rustrover-ron/actions/workflows/build.yml/badge.svg
