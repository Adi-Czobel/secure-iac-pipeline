# Secure IaC Pipeline

[![CI](https://github.com/Adi-Czobel/secure-iac-pipeline/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Adi-Czobel/secure-iac-pipeline/actions/workflows/ci.yml)
[![Policy checks](https://github.com/Adi-Czobel/secure-iac-pipeline/actions/workflows/policy.yml/badge.svg?branch=main)](https://github.com/Adi-Czobel/secure-iac-pipeline/actions/workflows/policy.yml)
[![Security checks](https://github.com/Adi-Czobel/secure-iac-pipeline/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/Adi-Czobel/secure-iac-pipeline/actions/workflows/security.yml)

A practice project for learning CI/CD with GitHub Actions. It builds a Docker image and
automatically checks Terraform and Kubernetes files for mistakes and unsafe settings.

"IaC" means Infrastructure as Code: describing servers and settings in files, so they can be
reviewed and checked like any other code.

## What runs, and when

**On a push to main or a pull request:**

- Builds the Docker image
- Checks that the Terraform code is formatted correctly and valid
- Checks the Terraform and Kubernetes files for unsafe settings, such as a container that is
  allowed to run as root
- Checks the Dockerfile for common mistakes
- Scans the files and the image for known security problems
- Looks for passwords or keys committed by accident

**Every week:** the security scans run again, because new problems are discovered all the time.

**When a version tag is pushed:** the release workflow is set up to build the image and publish
it to GitHub's container registry.

## Reading the results

Results are in the **Actions** tab, and the scan for known security problems also reports to the
**Security** tab. A failed check does not block a merge yet, because the main branch is not set
to require the checks.

## What is in the repo

The Terraform file and the Docker image are small examples. They give the pipeline something to
build and check, and they do not create real infrastructure.

```
.github/workflows/   the pipeline: ci, policy, security and release
Terraform/           a small Terraform example
Docker/              a small Docker image
kubernetes/          a sample app: namespace, service account, deployment, service, network policy
```

## Try it yourself

```bash
# Build and run the image
docker build -f Docker/dockerfile -t demo .
docker run --rm demo

# Check the Terraform code
terraform -chdir=Terraform init -backend=false
terraform -chdir=Terraform fmt -check
terraform -chdir=Terraform validate
```
