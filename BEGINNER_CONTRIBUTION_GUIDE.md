# Synthea - Beginner Contribution Guide

A comprehensive guide for absolute beginners looking to contribute to the [Synthea](https://github.com/synthetichealth/synthea) open-source project.

---

## Table of Contents

1. [About Synthea](#about-synthea)
2. [Contributing Guidelines Summary](#contributing-guidelines-summary)
3. [Prerequisites & Local Setup](#prerequisites--local-setup)
4. [Beginner-Friendly Contribution Opportunities](#beginner-friendly-contribution-opportunities)
5. [How to Submit a Contribution](#how-to-submit-a-contribution)
6. [Useful Links](#useful-links)

---

## About Synthea

Synthea is a **Synthetic Patient Population Simulator** that generates realistic (but not real) patient data and health records. It is developed by The MITRE Corporation and licensed under the Apache License 2.0. The project is written in **Java** and uses **Gradle** as its build tool.

Key features:
- Birth-to-death lifecycle simulation
- Over 90 disease modules
- Multiple output formats: HL7 FHIR (R4, STU3, DSTU2), C-CDA, CSV, CPCDS, Bulk FHIR
- Modular rule system with JSON-based generic modules
- Configuration-based demographics (defaults to Massachusetts Census data)

---

## Contributing Guidelines Summary

Synthea's contribution guidelines are documented on their [wiki](https://github.com/synthetichealth/synthea/wiki/Contributing). Here is a summary:

### Contribution Model
- Synthea uses the **fork-and-pull-request model** ([GitHub guide](https://docs.github.com/en/get-started/quickstart/contributing-to-projects))
- Fork the repo, make your changes in a branch, then submit a pull request

### What They Are Looking For
- **Review of existing disease modules** by medical students and professionals
- **New generic modules** (disease models defined in JSON)
- **Bug fixes** and code improvements
- **Answering questions** in GitHub Issues/Discussions
- **Editing/improving the Wiki**
- Items from their [Project Board](https://github.com/synthetichealth/synthea/projects/1)

### What to Avoid
- **External systems integrations** (ETL into OMOP, MongoDB, etc.) — these are considered out of scope
- **New sources of randomness** — all randomness must use `Person#rand*` methods, not `new Random()` or `System.currentTimeMillis()`

### Code of Conduct
The project has a [Code of Conduct](https://github.com/synthetichealth/synthea/blob/master/CODE_OF_CONDUCT.md) that contributors should follow.

---

## Prerequisites & Local Setup

### System Requirements
- **Git** (for cloning and version control)
- **Java JDK 17 or newer** (LTS versions 17 or 25 are strongly recommended)
  - Download from: https://www.oracle.com/java/technologies/downloads/#java17
  - Select JDK, not JRE
  - Verify with: `java -version`

### Installation Steps

1. **Fork the repository** on GitHub at https://github.com/synthetichealth/synthea

2. **Clone your fork:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/synthea.git
   cd synthea
   ```

3. **Build and run tests:**
   ```bash
   ./gradlew build check test
   ```
   On Windows, use `.\gradlew.bat` instead of `./gradlew`.

   A successful build should end with:
   ```
   BUILD SUCCESSFUL
   ```

4. **Generate a test patient:**
   ```bash
   ./run_synthea -p 1
   ```

5. **Run with options:**
   ```bash
   ./run_synthea -s 12345                     # With a specific seed
   ./run_synthea -p 100 Massachusetts Boston  # 100 patients in Boston
   ./run_synthea -g F -a 30-40               # Female patients aged 30-40
   ```

### Verified Working Environment
This setup was tested and confirmed working with:
- **OS:** Linux (Ubuntu)
- **Java:** OpenJDK 21.0.10
- **Gradle:** 9.2.1 (bundled wrapper)
- Build, check, and all tests pass successfully
- Patient generation works correctly

---

## Beginner-Friendly Contribution Opportunities

Synthea does not currently use a "good first issue" label, but the following categories are excellent starting points for beginners. They are ordered from easiest to most challenging.

### Category 1: Documentation Improvements (Easiest)

**No Java knowledge required.** These are great first contributions.

| Opportunity | Description | Difficulty |
|---|---|---|
| **Wiki improvements** | The project wiki has pages that could use better examples, clarification, or updated screenshots. Browse the [wiki](https://github.com/synthetichealth/synthea/wiki) and look for outdated or unclear content. | Very Easy |
| **README updates** | The README copyright year says 2017-2025. Small improvements like better formatting or clearer instructions are welcome. | Very Easy |
| **Javadoc improvements** | The build produces 100 warnings during Javadoc generation. Adding or fixing Javadoc comments on public classes/methods is a safe first contribution. | Easy |
| **Version info request** ([#1549](https://github.com/synthetichealth/synthea/issues/1549)) | Add Synthea version information to generated output files. This is a concrete feature request with clear scope. | Easy-Medium |

### Category 2: JSON Module Contributions (No Java Required)

**Requires healthcare domain knowledge but no programming.** Synthea's disease models are defined in JSON files and can be created using the visual [Module Builder](https://synthetichealth.github.io/module-builder/) tool — no coding experience needed.

| Opportunity | Description | Difficulty |
|---|---|---|
| **Review existing modules** | Use the [Module Gallery](https://github.com/synthetichealth/synthea/wiki/Module-Gallery) and [Module Builder](https://synthetichealth.github.io/module-builder/) to review disease modules and report inaccuracies as issues. | Easy |
| **Create new disease modules** | Design new conditions using the visual Module Builder. Follow the [Tutorial](https://github.com/synthetichealth/synthea/wiki/Module-Builder-Tutorial) and the [Generic Module Framework](https://github.com/synthetichealth/synthea/wiki/Generic-Module-Framework) docs. A recent community example: [PR #1631 - Scoliosis screening module](https://github.com/synthetichealth/synthea/pull/1631). | Medium |
| **Condition.category for SDoH** ([#1371](https://github.com/synthetichealth/synthea/issues/1371)) | Social Determinants of Health conditions are currently all categorized as "encounter-diagnosis" but some should use different categories. Fixing this involves editing JSON module files. | Medium |

### Category 3: Data Accuracy Bug Fixes (Good Beginner Bugs)

**Requires basic Java knowledge.** These involve fixing incorrect data values or ranges in the codebase.

| Issue | Description | Difficulty |
|---|---|---|
| **Platelet Distribution Width range** ([#1557](https://github.com/synthetichealth/synthea/issues/1557)) | The PDW lab value range is wrong (150-520 instead of ~17) and isn't commonly part of the CBC panel. Fix involves removing or correcting the value in a JSON module file. | Easy |
| **Heart failure panel miscategorized** ([#1558](https://github.com/synthetichealth/synthea/issues/1558)) | Heart failure tracking panel and NYHA classification are incorrectly marked as "Laboratory" in FHIR output. Should be "Cardiac Ultrasound" and "Risk Assessment" respectively. | Easy-Medium |
| **Malformed date in CSV** ([#1360](https://github.com/synthetichealth/synthea/issues/1360)) | `payer_transition` CSV data has malformed `END_YEAR` values like `292278994-08-17T07:12:55Z`. Likely a `Long.MAX_VALUE` date formatting issue. | Medium |
| **Height/weight at extremes** ([#1382](https://github.com/synthetichealth/synthea/issues/1382)) | Very high percentile height/weight simulations produce biologically implausible values. Investigation and fix needed in growth chart conversion code. | Medium |

### Category 4: Code Quality & Testing

**Requires Java knowledge.** Good for developers wanting to learn the codebase.

| Opportunity | Description | Difficulty |
|---|---|---|
| **Fix compiler warnings** | The build produces deprecation and unchecked operation warnings. Fixing these is a safe, low-risk contribution. (See [PR #1593](https://github.com/synthetichealth/synthea/pull/1593) as an example.) | Easy |
| **Add unit tests** | Improve test coverage. The project uses JUnit and tracks coverage via [Codecov](https://codecov.io/gh/synthetichealth/synthea). Look at `src/test/java/` for existing patterns. | Medium |
| **Checkstyle compliance** | The project uses Checkstyle. Review the rules and ensure all code is compliant. | Easy |

### Category 5: Feature Development (More Advanced)

**For those comfortable with Java and the Synthea architecture.**

| Issue | Description | Difficulty |
|---|---|---|
| **`--help` NullPointerException** ([#1646](https://github.com/synthetichealth/synthea/issues/1646)) | Running `synthea --help` with the JAR throws a NullPointerException. Likely a null check needed in `Config.set()` or `App.main()`. Clear stack trace provided. | Medium |
| **Duplicate primary keys in CSV** ([#1648](https://github.com/synthetichealth/synthea/issues/1648), [#1545](https://github.com/synthetichealth/synthea/issues/1545)) | CSV exports contain duplicate IDs in `claims_transactions`, `claims`, `encounters`, and `imaging_studies` tables. Related to [PR #1601](https://github.com/synthetichealth/synthea/pull/1601) which addressed UUID uniqueness. | Medium-Hard |
| **Dev env Docker image** ([#1614](https://github.com/synthetichealth/synthea/issues/1614)) | Create an official Docker image for a development environment. | Medium |
| **Flexporter for all FHIR R4 exporters** ([#1651](https://github.com/synthetichealth/synthea/issues/1651)) | Extend Flexporter support to all FHIR R4 exporters. Filed by a core maintainer. | Hard |

---

## Recommended First Contributions (Top 5 Picks for Absolute Beginners)

1. **Fix Javadoc warnings** — The build produces ~100 Javadoc warnings. Pick a few classes, add proper Javadoc comments. Zero risk of breaking anything.

2. **Fix Platelet Distribution Width** ([#1557](https://github.com/synthetichealth/synthea/issues/1557)) — Clear bug with a clear fix: remove PDW from the CBC panel definition in a JSON module file. Minimal code change.

3. **Fix compiler deprecation warnings** — Similar to [PR #1593](https://github.com/synthetichealth/synthea/pull/1593). Build with `-Xlint:deprecation` and update deprecated API calls.

4. **Review and report module inaccuracies** — Browse modules in the [Module Builder](https://synthetichealth.github.io/module-builder/), compare statistics with medical literature, and file issues with citations.

5. **Fix `--help` NullPointerException** ([#1646](https://github.com/synthetichealth/synthea/issues/1646)) — Clear stack trace, likely a simple null check fix. Good for learning the codebase entry point.

---

## How to Submit a Contribution

1. **Fork** the repository on GitHub
2. **Create a branch** for your change:
   ```bash
   git checkout -b fix/descriptive-branch-name
   ```
3. **Make your changes** and verify:
   ```bash
   ./gradlew build check test
   ```
4. **Commit** with a descriptive message:
   ```bash
   git add .
   git commit -m "Fix: brief description of the change"
   ```
5. **Push** to your fork:
   ```bash
   git push origin fix/descriptive-branch-name
   ```
6. **Open a Pull Request** on GitHub against `synthetichealth/synthea:master`
7. Describe your changes and reference any related issues (e.g., "Fixes #1557")

### Important Notes
- All randomness must use `Person#rand*` methods (never `new Random()`)
- Run the full test suite before submitting
- Follow existing code style (the project enforces Checkstyle)
- Be patient — maintainers are volunteers

---

## Useful Links

| Resource | URL |
|---|---|
| **Synthea GitHub** | https://github.com/synthetichealth/synthea |
| **Wiki** | https://github.com/synthetichealth/synthea/wiki |
| **Contributing Guide** | https://github.com/synthetichealth/synthea/wiki/Contributing |
| **Module Builder** (visual tool) | https://synthetichealth.github.io/module-builder/ |
| **Module Builder Tutorial** | https://github.com/synthetichealth/synthea/wiki/Module-Builder-Tutorial |
| **Generic Module Framework** | https://github.com/synthetichealth/synthea/wiki/Generic-Module-Framework |
| **Developer Setup** | https://github.com/synthetichealth/synthea/wiki/Developer-Setup-and-Running |
| **Common Configuration** | https://github.com/synthetichealth/synthea/wiki/Common-Configuration |
| **FAQ** | https://github.com/synthetichealth/synthea/wiki/Frequently-Asked-Questions |
| **Code of Conduct** | https://github.com/synthetichealth/synthea/blob/master/CODE_OF_CONDUCT.md |
| **Open Issues** | https://github.com/synthetichealth/synthea/issues?q=is%3Aissue+is%3Aopen |
| **Codecov (test coverage)** | https://codecov.io/gh/synthetichealth/synthea |
| **Customizer Tool** | https://synthetichealth.github.io/spt/#/customizer |
| **License** | Apache License 2.0 |

---

## Key Files and Directories for Developers

```
synthea/
├── src/main/java/org/mitre/synthea/
│   ├── engine/              # Core simulation engine (Module, State, Logic)
│   ├── export/              # Exporters (FHIR, CSV, C-CDA, etc.)
│   ├── helpers/             # Utility classes (Config, etc.)
│   └── world/              # Patient, Provider, geography
├── src/main/resources/
│   ├── modules/             # JSON disease modules (drop-in modules here)
│   ├── synthea.properties   # Default configuration
│   └── templates/           # Export templates
├── src/test/java/           # Unit tests (JUnit)
├── src/test/resources/      # Test fixtures
├── build.gradle             # Build configuration
├── gradlew                  # Gradle wrapper (Linux/Mac)
└── run_synthea              # Convenience run script
```
