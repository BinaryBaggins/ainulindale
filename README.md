# Ainulindalë

Ainulindalë is a standalone MIDI note editor for Java.

The project originated from note editor feature exploration in a Maestro fork.

## Current status

In development. The Maven module split and basic canonical domain are implemented alongside the legacy application. See the [domain implementation status](docs/architecture/domain-model.md#current-implementation-status), [module progress and remaining work](docs/architecture/module-architecture.md#implementation-progress-and-remaining-work), and [architecture decisions](docs/decisions/README.md).

## Requirements

- JDK 25
- Maven 3.9 or later in the 3.x series

## Build and check

Run the same command as CI from the repository root.

```sh
mvn --batch-mode --no-transfer-progress clean verify
```

The full reactor builds and tests Legacy. The six greenfield modules also run Error Prone during main and test compilation, Spotless at verify, and SpotBugs on production classes at Max effort and Medium threshold. Empty modules have no bytecode to analyze. SpotBugs reports appear in each populated module under `target/spotbugsXml.xml`.

## Format greenfield Java

Run these commands from the repository root. The first checks formatting. The second rewrites files, removes unused imports and sorts imports.

```sh
mvn -B -ntp -pl ainulindale-foundation,ainulindale-domain,ainulindale-editing,ainulindale-abc,ainulindale-midi,ainulindale-desktop spotless:check
mvn -B -ntp -pl ainulindale-foundation,ainulindale-domain,ainulindale-editing,ainulindale-abc,ainulindale-midi,ainulindale-desktop spotless:apply
```

Spotless uses the [Ainulindale Eclipse profile](config/formatting/Ainulindale.xml). Java formatting needs no Node.js installation. Review the diff after applying and run the full build before submitting changes.

For VS Code, open [Ainulindale.greenfield.code-workspace](Ainulindale.greenfield.code-workspace) with the Red Hat Java extension. It includes only the greenfield modules. Use **Format Document** for Java layout and the Maven command above for import cleanup. Automatic formatting is off. The repository-wide VS Code window disables Java formatting to protect Legacy. Keep Legacy out of the greenfield workspace.

## Test quality

The normal build checks each populated greenfield module independently with JaCoCo. Each module needs at least 80% line coverage and 90% branch coverage where branches exist. A clean build fails if tests or coverage data are missing. Open `target/site/jacoco/index.html` in the module for details. The XML report is beside it in `jacoco.xml`.

Run the separate mutation job from the repository root. The module list selects the greenfield reactor and `-am` builds its dependencies. The profile alone does not narrow the reactor.

```sh
mvn --batch-mode --no-transfer-progress -Pmutation -pl ainulindale-foundation,ainulindale-domain,ainulindale-editing,ainulindale-abc,ainulindale-midi,ainulindale-desktop -am clean verify
```

PIT mutates each module's own production classes. It requires at least 80% mutation coverage and 90% test strength. Mutation coverage includes uncovered mutations in the denominator. Test strength considers only mutations reached by tests. Inspect `target/pit-reports/index.html` and `target/pit-reports/mutations.xml` in each module. An unexpected zero mutations fails the run and has no score.

Legacy participates in the normal build without coverage or mutation analysis. ABC, MIDI and Desktop are N/A until their `src/main/java` directories exist. CI uploads each module's available HTML and XML reports together per tool, including after failures, with 30-day retention.

## License

Ainulindalë is licensed under the MIT License. See [LICENSE](LICENSE).
