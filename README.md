# Jenkins + Trivy: Container Security Scanning Pipeline

A CI/CD pipeline that builds a Docker image, scans it for known
vulnerabilities using Trivy, and blocks the build if any CRITICAL
vulnerabilities are found — a hands-on implementation of "shift-left"
container security.

## What this is

Jenkins (running in Docker) orchestrates a pipeline with four stages:

1. **Build Docker Image** — builds the sample Flask app into a container image
2. **Install Trivy** — installs Aqua Security's Trivy scanner
3. **Scan Image with Trivy** — generates a full vulnerability report (HIGH + CRITICAL)
4. **Security Gate** — re-scans filtering for CRITICAL only; if any are found,
   the pipeline fails and the image is blocked from proceeding

This mirrors how real DevSecOps pipelines gate deployments: a vulnerable
image never reaches a registry or a production environment.

## Setup

**Prerequisites:** Docker Desktop (WSL2 backend on Windows)

```bash
git clone https://github.com/sanjanapulla06/jenkins-trivy-pipeline.git
cd jenkins-trivy-pipeline
docker compose up -d
```

Get the initial admin password and finish Jenkins setup at http://localhost:8081:
```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Jenkins needs the Docker CLI to build images (only the socket is mounted by
default):
```bash
docker exec -u root jenkins apt-get update
docker exec -u root jenkins apt-get install -y docker.io
```

Create a Pipeline job named `security-scan-pipeline`, paste the contents of
`Jenkinsfile` into the pipeline script box, then copy the app into the
workspace:
```bash
docker cp sample-app jenkins:/var/jenkins_home/workspace/security-scan-pipeline/sample-app
```

Click **Build Now**.

## The remediation journey (the actual point of this project)

The first run used `python:3.9-slim` as the base image — deliberately, to
have something real for Trivy to catch.

**Run 1 — `python:3.9-slim`:** 51 vulnerabilities (44 HIGH, 7 CRITICAL).
Security Gate failed as designed, blocking the image. CRITICALs included an
OpenSSL heap buffer overflow (CVE-2026-31789) and a Perl regex vulnerability
(CVE-2026-13221) — both inherited from an outdated Debian base.

**Run 2 — upgraded to `python:3.13-slim`:** 26 vulnerabilities (22 HIGH, 4
CRITICAL). Upgrading the base image alone cut total findings by ~50% and
resolved the OpenSSL CRITICAL. The remaining 4 CRITICALs were all the same
underlying issue: `perl-base` (CVE-2026-13221 and three related CVEs),
still unpatched upstream in Debian 13 at the time of scanning (status:
`affected` / `fix_deferred`, not `fixed`). Perl isn't used by the Flask
app at all — it's bundled as part of the Debian base image.

**Run 3 — switched to `python:3.13-alpine`:** 0 vulnerabilities of any
severity in the base image scan; **Security Gate passed.** Alpine's
minimal package set doesn't ship Perl, which removed the entire CVE
class rather than waiting on an upstream patch.

| Run | Base Image | Total Vulns | CRITICAL | Gate Result |
|---|---|---|---|---|
| 1 | `python:3.9-slim` | 51 | 7 | ❌ Blocked |
| 2 | `python:3.13-slim` | 26 | 4 | ❌ Blocked |
| 3 | `python:3.13-alpine` | 0 | 0 | ✅ Passed |

## Why this matters (beyond "the build turned green")

- Base image choice has a bigger security impact than almost anything
  else in a Dockerfile — this alone took CRITICALs from 7 to 0 across
  two changes.
- Not every CVE is immediately fixable. Run 2's remaining CRITICALs
  had no upstream patch available yet — the right call there isn't
  panicking, it's understanding whether the vulnerable package is
  actually reachable by the application (Perl wasn't), and deciding
  whether to accept the risk, wait for a patch, or change the base
  image entirely (which is what happened in Run 3).
- This is what a real security gate is for: not to be a rubber stamp,
  but to force exactly this kind of investigation before a vulnerable
  image ships.

## Files

- `docker-compose.yml` — spins up Jenkins with Docker socket access
- `Jenkinsfile` — the pipeline: build → scan → gate
- `sample-app/Dockerfile` — the image under test (currently `python:3.13-alpine`)
- `sample-app/app.py` — minimal Flask app used as the build target

## Tools

Jenkins, Docker, Docker Compose, Trivy (Aqua Security)
