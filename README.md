# Refactor Engine — Freemium CLI

This repository distributes the **Freemium** build of **Refactor Engine**: a command-line tool that analyzes Maven (and read-only Gradle) projects and produces **structured JSON reports** about dependency removal candidates.

The Freemium JAR is **analysis-only** for Maven edits: it does **not** apply `pom.xml` changes, empirical removal trials, post-edit `mvn package`, or runtime validation. Those capabilities ship in the **Premium** edition (not published here).

---

## Repository layout (what to include when you publish)

| Item | Purpose |
|------|---------|
| **`refactor-engine-cli-freemium.jar`** | The runnable Freemium CLI. |
| **`web/`** | Next.js marketing site (Tailwind + Framer Motion, patterns aligned with [Aceternity UI](https://ui.aceternity.com/)). Sample Premium-style HTML lives under `web/public/reports/` and is linked from the home page. |
| **`examples/premium/`** (optional but recommended) | Sample **Premium** HTML reports (`*.html`) and **screenshots** of those reports in a browser, so visitors can see what the full Premium experience looks like (rich HTML narrative, diffs, expandables) compared to Freemium’s JSON-only export. |

Freemium itself only accepts **`--output` paths ending in `.json`**; Premium adds self-contained **`.html`/`.htm`** reports. The examples folder is **reference material** for “what Premium adds,” not something the Freemium JAR generates.

### Vercel

The repository root is an npm workspace (`package.json` runs `npm run build -w web`). On Vercel, connect the GitHub repo and keep the default **Install Command** (`npm install`) and **Build Command** (`npm run build`); no need to set a separate root directory unless you prefer building only from `web/`.

---

## Requirements

- **JDK 17 or newer** (`java -version`)
- For **Maven** projects under `--path`: **Apache Maven** (or **Maven Daemon**) on `PATH` so the tool can run `clean compile` / analysis subprocesses in your project
- For **Gradle-only** roots (`build.gradle[.kts]` + `gradlew`, no `pom.xml`): a working **`./gradlew`** in that project

---

## Downloads

Attach the Freemium shaded JAR from your build (version may match your release tag):

**`refactor-engine-cli-1.0.0-SNAPSHOT-freemium.jar`**

If you ship a release version (for example `1.0.0`), the filename becomes:

**`refactor-engine-cli-1.0.0-freemium.jar`**

Place the JAR in this repository root (or keep a single `releases/` folder — if you move it, adjust the `-jar` paths below).

---

## Verify the JAR

```bash
java -jar refactor-engine-cli-1.0.0-SNAPSHOT-freemium.jar --version
```

You should see output that includes **`Freemium`** and **`(freemium)`**.

---

## Quick start

Analyze a Maven project and write a JSON report (safe: no `pom.xml` edits in Freemium).

**Windows (Command Prompt)** — line continuation with `^`:

```bat
java -jar refactor-engine-cli-1.0.0-SNAPSHOT-freemium.jar analyze ^
  --path C:\absolute\path\to\your-maven-project ^
  --output report.json
```

**Windows (PowerShell)** — line continuation with backtick `` ` ``:

```powershell
java -jar refactor-engine-cli-1.0.0-SNAPSHOT-freemium.jar analyze `
  --path C:\absolute\path\to\your-maven-project `
  --output report.json
```

**macOS / Linux:**

```bash
java -jar refactor-engine-cli-1.0.0-SNAPSHOT-freemium.jar analyze \
  --path /absolute/path/to/your-maven-project \
  --output report.json
```

Optional: **`--dry-run`** is accepted; Freemium already behaves as analysis-only for Maven edits.

More verbose logs (optional):

```bash
java -Dcom.refactorengine.log=DEBUG -jar refactor-engine-cli-1.0.0-SNAPSHOT-freemium.jar analyze --path /path/to/project --output report.json
```

---

## Freemium limitations (summary)

- **`--output`**: **`.json` only** — `.html` / `.htm` exits with code **2**
- **No** empirical removal trials, **no** automatic `pom.xml` edits, **no** post-edit `mvn package` in this edition
- Premium-only flags (e.g. `--aggressive`, `--policy`, `--offline-trials`, `--validate-runtime`, `--runtime-*`) exit **2**
- **`--skip-tests false`** exits **2** (Freemium does not drive a full test-forcing package flow like Premium)

For the full matrix, see the upstream documentation in the main Refactor Engine repository if it is public.

---

## Exit codes

| Code | Meaning |
|------|--------|
| **0** | Success |
| **1** | Analysis or pipeline failure |
| **2** | Unsupported option for Freemium, or unsupported project layout under `--path` |

