# Contributing Guidelines

We welcome contributions to Underseerr!

## Process

1. **Fork** the repository and create your branch from `main`.
2. **Develop**: Ensure your code follows the shared style.
3. **Test**: Run unit tests (`./gradlew testDebugUnitTest`).
4. **Lint**: Run styling checks (`./gradlew lintDebug`).
5. **Submit**: Open a Pull Request against `main`.

## Commit Messages

We follow **Conventional Commits**:

* `feat`: New features.
* `fix`: Bug fixes.
* `docs`: Documentation changes.
* `refactor`: Code changes that neither fix a bug nor add a feature.

**Example**: `feat(notifications): add support for custom sounds`

## Coding Standards

* Follow **Clean Architecture** and **MVVM**.
* Prefer **Compose Multiplatform** components for shared UI.
* Ensure all new classes/functions are documented where appropriate.
