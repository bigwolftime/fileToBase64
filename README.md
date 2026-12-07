# fileToBase64

[![Build](https://github.com/bigwolftime/fileToBase64/actions/workflows/build.yml/badge.svg)](https://github.com/bigwolftime/fileToBase64/actions/workflows/build.yml)

Right-click a file in IntelliJ IDEA's **Project** tool window and choose one of these actions.

- **Convert File to Base64** copies the file's Base64 text.
- **Convert File to Base64 Then Decode** copies a shell command that decodes the text into `/tmp/dec`.

## Installation

Download the plugin ZIP from [GitHub Releases](https://github.com/bigwolftime/fileToBase64/releases/latest). In IntelliJ IDEA, open **Settings → Plugins**, then use the gear menu and choose **Install Plugin from Disk…**.

The plugin supports IntelliJ IDEA 2026.2 through 2026.3.x.

## Development

Run Gradle with JDK 21. The IntelliJ Platform Gradle Plugin selects Java 25 for compilation and testing.

```sh
./gradlew check buildPlugin
./gradlew verifyPlugin
./gradlew runIde
```

The installable ZIP is written to `build/distributions/`. The compatibility check runs against IntelliJ IDEA 2026.2.5 and 2026.3.1.

The project is based on the [IntelliJ Platform Plugin Template](https://github.com/JetBrains/intellij-platform-plugin-template).
