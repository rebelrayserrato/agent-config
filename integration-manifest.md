# Integration Manifest Reference

Use one record per integration.

```yaml
integration_id: github_repository
category: source_control
provider: github
purpose: Read code, create branches, and submit reviewed changes
environments:
  - development
  - staging
authentication: secret_vault_reference
allowed_agents:
  - software_engineer
  - engineering_manager
allowed_operations:
  - repository_read
  - branch_create
  - pull_request_create
restricted_operations:
  - protected_branch_push
  - repository_delete
human_approval_required:
  - production_merge
data_classification: confidential
rate_limits: provider_default
logging: required
health_check: configured
owner: human_owner
```

## Integration Categories

- Model provider
- Agent runtime
- Workflow engine
- Database
- Vector store
- File storage
- Identity provider
- Source control
- Deployment platform
- Analytics
- Email or messaging
- Billing
- Customer support
- Monitoring

All credentials must be referenced from a secret manager and must not be embedded in this file.
