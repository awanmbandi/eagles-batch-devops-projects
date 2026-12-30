# Repository Agent Guidance

## Project Purpose

This repository is a Maven-based Java web application and CI/CD demonstration project.
It contains a small JAR module and a deployable WAR module.

## Repository Layout

- `pom.xml`: Parent Maven reactor configuration.
- `server/`: JAR module containing application logic and JUnit tests.
- `webapp/`: WAR module containing the JSP/HTML web application.
- `Jenkinsfile`: Jenkins pipeline for build, test, analysis, publication, and deployment.
- `deploy.yaml`: Ansible playbook that deploys the WAR to Tomcat.
- `.github/workflows/maven-ci.yml`: GitHub Actions build and secret-scanning pipeline.
- `README.md` and `pipeline-env-requirements.md`: Environment setup documentation.

## Technology and Toolchain

- Use Java 25 for builds and validation.
- Use Maven 3.9.15 or a compatible Maven 3.9 release.
- The root Maven project targets Java 25 through `maven.compiler.release`.
- Do not use the Maven wrapper unless this repository adds it consistently.
- Preserve the multi-module reactor structure: `server` and `webapp`.
- Preserve Servlet 2.5 and JSP 2.2 APIs unless the task explicitly requests a Jakarta migration.

## Build Rules

Run all Maven commands from the repository root.

Use these standard validation commands:

```bash
mvn clean test-compile
mvn clean test
mvn clean verify
```

For quiet or CI-oriented output, use:

```bash
mvn --batch-mode --no-transfer-progress clean test-compile
mvn --batch-mode --no-transfer-progress clean test
```

Do not change the Maven group ID or artifact IDs unless the task explicitly requires it.
When changing dependencies, update parent dependency management and module-specific usages consistently.

## Source Changes

- Keep changes small and focused.
- Follow existing Java package conventions under `com.example`.
- Preserve public behavior unless the request explicitly changes it.
- Add or update JUnit tests for new behavior.
- Use JUnit 4 conventions already present in this repository.
- Do not introduce Spring Boot or another framework unless explicitly requested.
- Do not introduce a framework migration while performing a Java runtime upgrade.

## Testing and Verification

- Compile both main and test sources before finalizing changes.
- Run the full test suite for every application behavior change.
- Report baseline failures separately from upgrade-induced failures.
- Fix all relevant test failures rather than excluding failing tests.
- Do not add test skips without an explicit reason.
- Verify that `webapp/target/webapp.war` exists after packaging changes.

## CI/CD Security

- Never commit credentials, tokens, passwords, private keys, or secret URLs.
- Gitleaks must remain the first job in GitHub Actions workflows.
- The build job must depend on successful secret scanning.
- Jenkins credentials must come from Jenkins credential bindings.
- SonarQube authentication must use the `sonarqube-token` credential ID.
- Do not add SonarQube, Nexus, SSH, Slack, database, or cloud credentials directly to pipeline files.
- Use environment variables or secret stores for deployment credentials.
- Revoke and rotate credentials that were previously exposed.

## Jenkins and GitHub Actions

- Jenkins remains the primary legacy deployment pipeline.
- GitHub Actions provides build validation and secret scanning.
- Keep CI JDK configuration aligned with Java 25.
- Keep artifact generation aligned with `webapp/target/webapp.war`.
- Do not deploy directly from a pull request.
- Deployment stages may require manual approval for stage and production environments.

## Deployment

- `deploy.yaml` deploys the WAR to `/var/lib/tomcat/webapps`.
- Preserve Ansible variable names unless deployment requirements change.
- Avoid hardcoding hostnames and workspace-specific paths.
- Validate the WAR artifact before copying it to target servers.

## Git Workflow

- Create a descriptive feature branch before implementation.
- Keep uncommitted changes limited to the task scope.
- Commit coherent changes with a clear imperative subject.
- Do not amend or rewrite existing commits unless explicitly requested.
- Do not discard unrelated user changes.
- Before committing, inspect the diff and repository status.

## Documentation

- Update `README.md` when setup, build, test, or deployment instructions change.
- Update pipeline documentation when CI/CD stages or required credentials change.
- Document compatibility risks and residual runtime concerns.
- Do not leave placeholder values or unresolved TODOs in implementation changes.

## Completion Checklist

Before reporting a task complete:

1. Review the full diff.
2. Confirm Java 25 and Maven compatibility.
3. Compile main and test sources.
4. Run tests.
5. Package the WAR when packaging or webapp changes are involved.
6. Scan for sensitive information.
7. Confirm that no unrelated files were changed.
8. Summarize validation commands and their results.
