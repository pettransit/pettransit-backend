# Install a development tool on Windows

How we install development tools on the Windows machine. Worked example: **Eclipse Temurin 25**, installed on 2026-12-08 ([ADR-0005](../adr/0005-java-25-and-spring-boot-4.md), [ADR-0019](../adr/0019-local-development-environment-wsl2.md)). The same five steps apply to any other tool (GitHub CLI, Node.js LTS…).

## The five steps

### 1. Check the starting point
Before installing anything, find out what is already there. Otherwise you cannot explain the result afterwards.

```powershell
winget --version
java -version
(Get-Command java -All).Source
[Environment]::GetEnvironmentVariable('JAVA_HOME','Machine')
```

Starting point for Temurin: Oracle JDK 21 was active through `C:\Program Files\Common Files\Oracle\Java\javapath`, older JDKs were in `C:\Program Files\Java\`, and `JAVA_HOME` was not set.

### 2. Find the exact package
```powershell
winget search EclipseAdoptium.Temurin.25
```
Pick the package **id**, not the display name. Check that the publisher is the official one: Eclipse Adoptium publishes Temurin. Prefer the JDK package, because the JRE cannot compile.

### 3. Learn what the installer can do
The default install is not always what we need. The Temurin MSI has optional features, and the one that sets `JAVA_HOME` (`FeatureJavaHome`) is **off by default**. Gradle and the IDEs rely on `JAVA_HOME`, so we turn it on.

| MSI feature | Effect |
|---|---|
| `FeatureMain` | The JDK itself |
| `FeatureEnvironment` | Adds `bin` to the machine `PATH` |
| `FeatureJarFileRunWith` | Associates `.jar` files with `javaw` |
| `FeatureJavaHome` | Sets the machine variable `JAVA_HOME` |

### 4. Install
```powershell
winget install --id EclipseAdoptium.Temurin.25.JDK --exact --source winget --accept-package-agreements --accept-source-agreements --custom "ADDLOCAL=FeatureMain,FeatureEnvironment,FeatureJarFileRunWith,FeatureJavaHome"
```
- `--exact --source winget`: only that id, from the official source.
- `--custom`: arguments added to the installer's own arguments (here, the MSI features).
- The install is machine-wide, so Windows shows a **UAC prompt**. If the prompt is rejected or times out, winget reports installer exit code `1602` ("user cancelled") and nothing is changed.

### 5. Verify in a new terminal
Environment variables are read when a process starts, so terminals that were already open keep the old values.

```powershell
java -version
javac -version
$env:JAVA_HOME
(Get-Command java -All).Source
```

Expected result for Temurin, and what we got:
- `java -version` → `OpenJDK Runtime Environment Temurin-25.0.5.1+2`.
- `JAVA_HOME` → `C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot\`.
- The first `java.exe` in the list is Temurin's. The installer **prepends** its `bin` to the machine `PATH`, ahead of Oracle's `javapath`, so it wins over any other JDK already installed.

## Notes
- **Updates:** `winget upgrade EclipseAdoptium.Temurin.25.JDK`. A new patch version installs into a new folder, and the installer updates `JAVA_HOME` and `PATH`.- **CI is not affected:** GitHub Actions installs its own JDK (Phase 5). This guide only covers the local machine.
