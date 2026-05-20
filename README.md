# Android Reverse Engineering & API Extraction - Codex Plugin

A local Codex plugin for decompiling Android APK/XAPK/JAR/AAR files and extracting HTTP APIs used by the app, including Retrofit endpoints, OkHttp calls, hardcoded URLs, and authentication patterns.

## What It Does

| Capability | Description |
|------------|-------------|
| **Decompile** | APK, XAPK, JAR, and AAR files with jadx and Fernflower/Vineflower |
| **Extract APIs** | Find Retrofit endpoints, OkHttp calls, hardcoded URLs, auth headers, and tokens |
| **Trace call flows** | Follow paths from Activities/Fragments through ViewModels and repositories down to HTTP calls |
| **Analyze structure** | Review manifest, packages, app architecture, and library usage |
| **Handle obfuscation** | Use string literals, URL patterns, and library calls to navigate ProGuard/R8 output |

## Requirements

Required:

- Java JDK 17+
- jadx CLI

Optional but recommended:

- Vineflower or Fernflower for better Java output on complex code
- dex2jar for Fernflower-based APK/DEX workflows

Detailed dependency setup is documented in:

```text
plugins/android-reverse-engineering/skills/android-reverse-engineering/references/setup-guide.md
```

## Local Installation

This plugin is intended for local installation only.

From the repository root, run:

```powershell
codex plugin marketplace add .
codex plugin add android-reverse-engineering@android-reverse-engineering-skill
```

Check the result:

```powershell
codex plugin list --marketplace android-reverse-engineering-skill
```

Expected status:

```text
android-reverse-engineering@android-reverse-engineering-skill (installed, enabled)
```

After installation, start a new Codex session so the skill can be loaded.

## Usage

Use natural language in Codex:

```text
Decompile this APK and summarize its structure.
```

```text
Extract API endpoints from this Android app.
```

```text
反编译这个 APK 并提取 API 接口。
```

The plugin includes one Codex skill:

```text
android-reverse-engineering
```

## Manual Scripts

The helper scripts can also be run directly.

PowerShell:

```powershell
# Check dependencies
.\plugins\android-reverse-engineering\skills\android-reverse-engineering\scripts\check-deps.ps1

# Install a missing dependency
.\plugins\android-reverse-engineering\skills\android-reverse-engineering\scripts\install-dep.ps1 jadx
.\plugins\android-reverse-engineering\skills\android-reverse-engineering\scripts\install-dep.ps1 vineflower

# Decompile APK with jadx
.\plugins\android-reverse-engineering\skills\android-reverse-engineering\scripts\decompile.ps1 app.apk

# Decompile XAPK
.\plugins\android-reverse-engineering\skills\android-reverse-engineering\scripts\decompile.ps1 app-bundle.xapk

# Decompile with Fernflower
.\plugins\android-reverse-engineering\skills\android-reverse-engineering\scripts\decompile.ps1 --engine fernflower library.jar

# Run both engines and compare
.\plugins\android-reverse-engineering\skills\android-reverse-engineering\scripts\decompile.ps1 --engine both --deobf app.apk

# Find API calls
.\plugins\android-reverse-engineering\skills\android-reverse-engineering\scripts\find-api-calls.ps1 output\sources\
.\plugins\android-reverse-engineering\skills\android-reverse-engineering\scripts\find-api-calls.ps1 output\sources\ -Retrofit
.\plugins\android-reverse-engineering\skills\android-reverse-engineering\scripts\find-api-calls.ps1 output\sources\ -Urls
```

Bash:

```bash
# Check dependencies
bash plugins/android-reverse-engineering/skills/android-reverse-engineering/scripts/check-deps.sh

# Install a missing dependency
bash plugins/android-reverse-engineering/skills/android-reverse-engineering/scripts/install-dep.sh jadx
bash plugins/android-reverse-engineering/skills/android-reverse-engineering/scripts/install-dep.sh vineflower

# Decompile APK with jadx
bash plugins/android-reverse-engineering/skills/android-reverse-engineering/scripts/decompile.sh app.apk

# Decompile XAPK
bash plugins/android-reverse-engineering/skills/android-reverse-engineering/scripts/decompile.sh app-bundle.xapk

# Decompile with Fernflower
bash plugins/android-reverse-engineering/skills/android-reverse-engineering/scripts/decompile.sh --engine fernflower library.jar

# Run both engines and compare
bash plugins/android-reverse-engineering/skills/android-reverse-engineering/scripts/decompile.sh --engine both --deobf app.apk

# Find API calls
bash plugins/android-reverse-engineering/skills/android-reverse-engineering/scripts/find-api-calls.sh output/sources/
bash plugins/android-reverse-engineering/skills/android-reverse-engineering/scripts/find-api-calls.sh output/sources/ --retrofit
bash plugins/android-reverse-engineering/skills/android-reverse-engineering/scripts/find-api-calls.sh output/sources/ --urls
```

## Repository Structure

```text
android-reverse-engineering-skill/
├── .agents/
│   └── plugins/
│       └── marketplace.json                # Local Codex marketplace manifest
├── .codex-plugin/
│   └── marketplace.json                    # Compatibility marketplace manifest
├── plugins/
│   └── android-reverse-engineering/
│       ├── .codex-plugin/
│       │   └── plugin.json                 # Codex plugin manifest
│       └── skills/
│           └── android-reverse-engineering/
│               ├── SKILL.md                # Core workflow
│               ├── references/
│               │   ├── setup-guide.md
│               │   ├── jadx-usage.md
│               │   ├── fernflower-usage.md
│               │   ├── api-extraction-patterns.md
│               │   └── call-flow-analysis.md
│               └── scripts/
│                   ├── check-deps.sh
│                   ├── check-deps.ps1
│                   ├── install-dep.sh
│                   ├── install-dep.ps1
│                   ├── decompile.sh
│                   ├── decompile.ps1
│                   ├── find-api-calls.sh
│                   └── find-api-calls.ps1
├── LICENSE
└── README.md
```

## References

- [jadx - Dex to Java decompiler](https://github.com/skylot/jadx)
- [Fernflower - JetBrains analytical decompiler](https://github.com/JetBrains/fernflower)
- [Vineflower - Fernflower community fork](https://github.com/Vineflower/vineflower)
- [dex2jar - DEX to JAR converter](https://github.com/ThexXTURBOXx/dex2jar)
- [apktool - Android resource decoder](https://apktool.org/)

## Disclaimer

This plugin is provided strictly for lawful purposes, including security research, authorized testing, interoperability analysis, malware analysis, education, and CTF work.

You are responsible for ensuring that your use complies with applicable laws, regulations, and terms of service.

## License

Apache 2.0. See [LICENSE](LICENSE).
