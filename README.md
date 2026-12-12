# Café Atlas --- CI/CD Pipeline with GitHub Actions

A small Python data pipeline that processes sales CSV files from six
Moroccan cities and publishes a validated sales report.

The project demonstrates a practical CI/CD workflow using GitHub
Actions, branch protection, automated testing, Docker, GitHub Container
Registry, manual deployment approval, and GitHub Pages.

## Architecture

> Save the generated architecture diagram in the repository root as
> `architecture.png`.

![Café Atlas CI/CD architecture](ci_cd/architecture.png)

## Project goals

-   Run automated checks on every Pull Request before code can be
    merged.
-   Protect `main` with required reviews and a successful CI status
    check.
-   Reject invalid data before it can reach the published report.
-   Deploy the same Docker image that was built and tested, after human
    approval.
-   Make each deployment traceable through the Git commit SHA.