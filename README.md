# Northgate Click & Collect CI/CD Pipeline

A proof-of-concept delivery pipeline for Northgate Retail's click-and-collect stock service.

## Overview

Northgate releases software four times a year by hand. Each release takes four to six hours on a Saturday night, follows a nine-page checklist, and two of last year's four releases had to be rolled back. In February, a fault stopped confirmation emails for 36 hours before store staff noticed.

This repository wraps one small Northgate service in an automated pipeline. Every change is tested, scanned and packaged automatically, and the environment it runs in is described in code. Every step is recorded in GitHub, so it is easy to see what has happened, when, and who did it. This is the evidence Northgate's board has asked for.

## Architecture

![Architecture diagram](docs/architecture.png)

Everything up to the stored image runs automatically in the cloud on GitHub. Deployment is run locally with one Terraform command.

## How the pipeline works

Code is pushed to a branch. Secret scanning with push protection blocks known secrets, such as access tokens, before they reach GitHub.

Changes only reach the main branch through a pull request. Branch protection blocks the merge unless every check passes.

GitHub Actions runs the tests on a fresh machine on every push and pull request. The build fails if test coverage drops below 55 percent.

pip-audit checks every library against known vulnerabilities and fails the build if one is found.

Only if all checks pass is the Docker image built and published to the GitHub Container Registry.

Terraform then builds the network, database and app containers from the files in the infra folder.

Finally, the /health endpoint checks the app can reach its database, and a simple monitor script can flag an app that is up but slow.

## Why these tools

GitHub and GitHub Actions are free, widely used as a standard, and easy enough to maintain. Actions runs on GitHub's machines, so there is no server for Northgate's two infrastructure staff to look after.

Docker gives a clean place to build, with all of the app's requirements packaged up, so it runs the same everywhere. Building it in the pipeline also keeps local files such as the .env file out of the image.

Terraform describes the environment as files, so it can be rebuilt the same way every time and manual changes are detected.

## How this addresses Northgate's challenges

Testing currently takes about a week by hand. Now tests run automatically on every change, in minutes.

Two of four releases were rolled back last year. Now broken changes are blocked before they reach the main branch.

Rollback currently means a two-hour restore from backup. Now it is one command that redeploys the previous image version, as long as that version is kept.

There is no shared environment that matches production. Now the environment is built from the same files every time.

The February fault went unnoticed for 36 hours. Now the health check and response-time monitoring flag problems straight away.

The board wants evidence, not assurances. Every run, check and merge is now recorded in GitHub.

Customer data must not be exposed. Secrets are kept out of the code, and scanning blocks leaked secrets and vulnerable libraries.

Deployment still needs someone to run one command. The full list of limitations is in the technical commentary and the decision log.

## Evidence

Screenshots of the pipeline, gate, scans, Terraform and deployment are in the docs/screenshots folder. Decisions and their reasoning are in DECISIONS.md.

## Running it locally

Build and run the app in Docker:

    docker build -t northgate-clickcollect:dev .
    docker run -p 8000:5000 --name northgate northgate-clickcollect:dev

The service is then at http://localhost:8000. Check its health at http://localhost:8000/health. Run the tests with:

    pip install -r requirements-dev.txt
    python -m pytest
If you have the Microsoft Store version of Python, use py -m pytest instead.

## Deploying with Terraform

Set a database password in your shell, never in a file, then from the infra folder run:

```
terraform init
terraform apply -var-file=envs/staging.tfvars -var app_image=<image>
```

In PowerShell, wrap each argument in quotes. See infra/README.md for details.

## Endpoints

| Method | Path                                   |
|--------|----------------------------------------|
| GET    | /health                                |
| GET    | /api/stores                            |
| GET    | /api/stores/{store_id}/stock/{sku}     |
| POST   | /api/reservations                      |
| GET    | /api/reservations/{reference}          |

## Configuration

| Variable      | Default                      |
|---------------|------------------------------|
| DATABASE_URL  | sqlite:///clickcollect.db    |
| STORE_CONFIG  | config/stores.yaml           |
| PORT          | 5000                         |

