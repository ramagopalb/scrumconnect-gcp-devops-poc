# Scrumconnect GCP DevOps POC

A focused POC for the Scrumconnect DevOps Engineer role (JobServe ref `fl5wk`), demonstrating:
- CI/CD blueprint coverage for GCP Cloud Build, GitHub Actions, and GitLab CI
- Terraform-driven platform baseline for Kubernetes/Cloud Run style deployment
- Observability profile checks for Cloud Monitoring, Cloud Logging, and Grafana
- Authentication policy validation for OAuth/SAML readiness

## Features
- **Pipeline matrix engine**: Emits a normalized stage plan across 3 CI systems.
- **Infrastructure profile**: Produces a Terraform-first GCP deployment profile.
- **Security/auth policy validator**: Verifies OAuth/SAML and mandatory controls.
- **Observability validator**: Checks required metrics/logs/traces/alerts coverage.
- **CLI demo**: One command to generate and validate an example platform profile.

## Quick Start
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
pytest -q
python -m src.main --demo
```

## Project Layout
```text
scrumconnect-gcp-devops-poc/
  README.md
  requirements.txt
  src/
    main.py
    pipeline_blueprint.py
    platform_profile.py
    policy_validator.py
  tests/
    test_pipeline_blueprint.py
    test_policy_validator.py
```

## Why this aligns to the JD
- Maps to **GCP + GitHub-centric CI/CD pipelines** requirement.
- Encodes **Terraform + Kubernetes/Cloud Run** platform concerns.
- Verifies **OAuth/SAML** policy presence.
- Ensures **Cloud Monitoring/Logging observability readiness** before release.

## License
POC for job application/demo use.
