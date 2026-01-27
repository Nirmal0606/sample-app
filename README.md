# Sample App

## Overview

`Sample App` is a placeholder application repository representing a project developed by the development team. Its primary purpose in this setup is to **act as the source code repository** that triggers automated tests whenever new code is pushed to key branches.

This repository is integrated with a **CI/CD workflow** that triggers the Selenium/Cucumber automation tests hosted in a separate repository (`qa-selenium-cucumber-project`) whenever changes are made to the `develop` or `main` branches.

---

## Workflow Triggering

### Workflow Flow

1. A developer pushes code to `develop` or `main` branch of `sample-app`.
2. GitHub Actions in `sample-app` triggers a **repository dispatch** event.
3. The dispatch event calls the workflow in the **automation repository** (`qa-selenium-cucumber-project`).
4. Selenium and Cucumber automated tests are executed in the automation repository against the latest changes in `sample-app`.

