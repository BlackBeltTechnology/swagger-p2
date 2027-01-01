# Swagger P2 Site - Project Documentation

## Project Overview


**Repository:** BlackBeltTechnology/swagger-p2
**License:** Eclipse Public License 2.0 (EPL-2.0)
**Java Version:** 21
**Build System:** Maven 3.9.4 with Maven Wrapper (`./mvnw`)

1. Builds an Eclipse P2 repository (update site) that wraps `io.swagger:swagger-core:1.5.24` and its transitive dependencies as OSGi bundles
2. Generates P2 metadata (`content.xml`, `artifacts.xml`) so Eclipse-based tools can install Swagger via standard Update Site mechanism
3. Packages the P2 repository as a distributable ZIP archive
4. Deploys to JUDO Nexus (internal), Maven Central (Sonatype), and JUDO Nexus P2 site via WebDAV

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Directory Structure

```
swagger-p2/
├── pom.xml                    # Root POM — build config, plugins, profiles, version
├── mvnw / mvnw.cmd            # Maven Wrapper scripts (Unix / Windows)
├── .mvn/
│   ├── extensions.xml         # Wagon extensions (file, WebDAV) for deployment
│   ├── jvm.config             # JVM heap settings: -Xms1024m -Xmx2048m
│   └── wrapper/               # Maven Wrapper JAR and properties
├── src/
│   └── assembly/
│       └── assembly.xml       # Assembly descriptor for ZIP packaging
├── .github/
│   ├── workflows/             # GitHub Actions CI/CD pipelines
│   ├── CIFLOW.md              # CI/CD workflow documentation with diagrams
│   ├── ISSUE_TEMPLATE/        # Bug report, feature request templates
│   ├── dependabot.yml         # Automated dependency update config (Maven, daily)
│   └── labels.yml             # GitHub label definitions
├── openspec/                  # OpenSpec configuration and specs
│   ├── config.yaml
│   ├── specs/
│   └── changes/
├── .vscode/settings.json      # VS Code Java settings
├── .zed/settings.json         # Zed editor Java settings
├── README.md                  # Project introduction and quick start
├── CONTRIBUTING.md            # Development guide and submission guidelines
└── LICENSE.txt                # EPL-2.0 full license text
```

## Core Modules

This is a **single-module packaging project** — there are no Maven submodules and no Java source code.

| Component | Type | Purpose |
|-----------|------|---------|
| `pom.xml` | Build config | Declares `swagger-core:1.5.24` as the artifact to wrap, configures p2-maven-plugin and assembly |
| `src/assembly/assembly.xml` | Assembly descriptor | Defines how `target/repository/` is packaged into a ZIP with `-site` classifier |
| `.mvn/extensions.xml` | Maven extension | Loads `wagon-file` and `wagon-webdav-jackrabbit` for deployment transport |

## Technology Stack

### Core Technologies
- **Eclipse P2** — provisioning platform for OSGi bundle distribution
- **p2-maven-plugin 2.0.0** — generates P2 repository metadata from Maven artifacts
- **maven-assembly-plugin 3.4.2** — packages repository as distributable ZIP
- **flatten-maven-plugin 1.3.0** — resolves CI-friendly `${revision}` version property

### Build & Quality
- **Maven 3.9.4** via Maven Wrapper
- **Java 21** (Zulu distribution)
- **sign-maven-plugin 1.1.0** — GPG artifact signing
- **wagon-webdav-jackrabbit 3.5.2** — WebDAV transport for P2 site upload
- **nexus-staging-maven-plugin** — Maven Central release staging

## Build Commands

```bash
# Full build — generates P2 repository and ZIP
./mvnw clean install

# Build without tests (functionally same for this project)
./mvnw clean install -DskipTests

# Package only (no install to local repo)
./mvnw clean package

# Deploy snapshot to JUDO Nexus
./mvnw clean deploy -Prelease-judong

# Deploy to Maven Central
./mvnw clean deploy -Prelease-central,sign-artifacts

# Upload P2 site to JUDO Nexus P2 repository
./mvnw clean deploy -Prelease-p2-judong

# Test deployment to local /tmp
./mvnw clean deploy -Prelease-dummy

# Check effective version
./mvnw help:evaluate -Dexpression=project.version -q -DforceStdout
```

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `sign-artifacts` | GPG-sign all artifacts before deployment |
| `release-dummy` | Deploy to local `/tmp` directory for testing |
| `release-judong` | Deploy to JUDO Nexus (snapshots and releases) |
| `release-central` | Deploy to Maven Central via Sonatype OSSRH |
| `release-p2-judong` | Upload P2 site to JUDO Nexus P2 repository via WebDAV |
| `generate-github-asciidoc-diagrams` | Generate PNG CI/CD diagrams from AsciiDoc |
| `update-source-code-license` | Apply EPL-2.0 headers to source files |

## Key Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | Main build configuration: plugins, profiles, deployment targets, version |
| `.mvn/extensions.xml` | Wagon extensions for file and WebDAV transport |
| `.mvn/jvm.config` | JVM memory settings (`-Xms1024m -Xmx2048m`) |
| `.mvn/wrapper/maven-wrapper.properties` | Maven version and download URL |
| `src/assembly/assembly.xml` | ZIP packaging descriptor for P2 site |
| `.github/workflows/build.yml` | Main CI/CD build pipeline |
| `.github/workflows/release.yml` | Manual release workflow |
| `.github/dependabot.yml` | Automated Maven dependency updates (daily) |

## Development Environment

**Required:**
- Java 21 JDK (Zulu distribution recommended)
- Maven 3.9.4+ (or use `./mvnw` wrapper which downloads it automatically)
- Git

**For deployment (optional):**
- GPG keys configured for artifact signing
- JUDO Nexus credentials in `~/.m2/settings.xml` (server ID: `judong-nexus-distribution`)
- Sonatype OSSRH credentials in `~/.m2/settings.xml` (server ID: `ossrh`)

## Git Workflow

- **Main Branch:** `develop`
- **Versioning:** CI-friendly `${revision}` property, currently `1.0.4-SNAPSHOT`
- **Branching model:** GitFlow — `develop`, `feature/JNG-*`, `release/*`, `bugfix/JNG-*`, `support/JNG-*`, `hotfix/JNG-*`, `master`
- **Commit convention:** Every commit must include a JIRA ticket number (`JNG-XXX`)
- **CI/CD:** GitHub Actions on `judong` custom runner; see [CIFLOW.md](.github/CIFLOW.md) for detailed workflow diagrams

## Important Notes

1. This project has **no Java source code** — it is purely a build/packaging project that wraps a Maven artifact as an Eclipse P2 site
2. The `${revision}` property in `pom.xml` is the single source of truth for the project version; the `flatten-maven-plugin` resolves it during build
3. The `p2-maven-plugin` runs during the `package` phase and generates the P2 site at `target/repository/`
4. WebDAV deployment (profile `release-p2-judong`) uploads to a versioned path: `p2-judong/swagger-p2/<version>/`
5. Maven Central deployment requires both `release-central` and `sign-artifacts` profiles to be active
6. Dependabot is configured to check Maven plugin updates daily but ignores `guava`, `slf4j-api`, and `jruby-complete`

## Related Documentation

- [README.md](README.md) — Project introduction and quick start
- [CONTRIBUTING.md](CONTRIBUTING.md) — Development environment, branching, and submission guidelines
- [.github/CIFLOW.md](.github/CIFLOW.md) — CI/CD workflow documentation with Mermaid diagrams
- [JUDO Community CONTRIBUTING](https://github.com/BlackBeltTechnology/judo-community/blob/develop/CONTRIBUTING.adoc) — Parent project contribution guide

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the
per-file record for the files in that directory. This module-root `AGENTS.md`
holds doctrine + architecture pointers only — never a per-file index.

**Keep the root lean.** This file loads into every agent turn — every byte costs
tokens on every turn. A verbose root file buries the rules the model must follow
(signal dilution) and measurably degrades adherence; a lean file keeps doctrine
salient. Default assumption: your update does NOT belong in the root — route it
by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/architecture.md` or a `docs/<topic>.md` |
| End-user / developer setup | `README.md` |
| Cross-cutting rule every agent needs every turn (rare) | this module-root `AGENTS.md` |

**Read before editing (chain walk).** Before editing a file, read the nearest
`AGENTS.md` chain root→leaf so you know the file's recorded purpose, contracts,
and change history. Do not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row
in the nearest directory `AGENTS.md`: find the file's row, update its purpose in
place; if absent, add it in path-alphabetical order. New directory → scaffold
its `AGENTS.md`. One row per file. The purpose carries a one-line summary, key
exported symbols, contracts/invariants, and `See change: <id>` history.

**Row style (caveman).** Short declarative fragments. Drop articles. Subject →
verb → object, present tense. One fact per row. Prefer concrete tokens (paths,
symbols, env vars) over prose. Keep identifiers verbatim.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi
auto-injects a directory `AGENTS.md` on every turn when cwd sits at/below it, so
an over-large directory `AGENTS.md` is not supported. Split it file-based: a row
exceeding the length threshold promotes to a per-file `<File>.AGENTS.md`
sidecar carrying that file's full detail (including every `See change:`). The
sidecar is pull-only — its name is not `AGENTS.md`, so pi never auto-injects it
— yet it stays search-indexed (`agents` doc_type). The directory `AGENTS.md`
keeps a one-line summary plus a `→ see `<File>.AGENTS.md`` pointer. Rows within
the threshold stay verbatim (lossless).

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line
purpose + key exports per file, not raw bytes. **This fires on the ACTION, not
the intent** — before you `grep`/`rg` for a symbol, `cat`/read a file to learn
what it does, or chase an import, the kb call goes first. It fires **even
mid-task when you already know the file**; knowing the file does not exempt you.
When your reflex is the left column, run the right column instead:

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" src/` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` — tree indexes key exports per file |
| `grep -rn "feature\|topic" src/` — how does X work / where's X handled | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` — one-line purpose + exports + change history |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through (explicit):** if the kb call returns nothing relevant, `rg` /
source read is allowed — then add the missing directory `AGENTS.md` row per the
WRITE discipline. kb does NOT replace grep; it goes first.

<!-- dox-check -->
## Pull request check for `AGENTS.md` rows

`.github/workflows/dox.yml` reports on a pull request: a changed file whose row was not updated, a new file in
`src/` without a row, a new source directory in `src/` without an `AGENTS.md`, and a row that names a missing file.
Files in the repository root are not checked. With `--mode warn` in the workflow it only reports, with `--mode fail`
it fails the pull request. Run it before you push: `python3 .github/scripts/check-dox.py --base origin/develop`
(`origin/master` in a repository without `develop`).

Rows still right after the change? End a commit message with an empty line and then this line:
`Dox-Unchanged: <reason>`
It counts for every unchanged row of the pull request, so read them all first.
