# Blood Pressure Category Calculator - CI/CD Pipeline

ASP.NET Core Razor Pages app (.NET 10) that shows the blood pressure category and the Mean Arterial Pressure (MAP) for a systolic/diastolic reading. Built for the CSD CA1 project at TU Dublin, based on https://github.com/gclynch/bp.

## Pipeline (GitHub Actions)
- **CI** (every pull request and main): build, unit tests (MSTest) with an 80% coverage gate, BDD tests (Reqnroll), code analysis (SonarCloud), dependency check (OWASP Dependency-Check)
- **CD** (main only): provision Azure with Bicep, deploy to the staging slot, E2E tests (Playwright), load test (k6), security scan (OWASP ZAP), manual approval, blue/green swap to production
- **Stop environment**: deletes the web app and its plan to save cost; the next pipeline run recreates them

## Folders
`BPCalculator` (app), `BPCalculator.UnitTests`, `BPCalculator.BDDTests`, `e2e` (Playwright), `performance` (k6), `infra` (Bicep), `.github/workflows` (pipelines)