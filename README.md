# Centralized Logging System
By Abdul Hameed Ansari Mohammed — Site Reliability Engineer | Cloud DevOps Engineer, Atlanta, GA.
## Stack
ELK Stack, Fluent Bit
## How it flows
App Logs -> Fluent Bit -> Elasticsearch -> Kibana
## Run / validate
```bash
docker compose config
```
## Notes
Production patterns: least-privilege IAM, pinned versions, health checks, rollback by reverting Git.
