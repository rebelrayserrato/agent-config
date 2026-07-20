# Company Blueprint Reference

## Company

- Mission
- Products and services
- Operating constraints
- Human owner
- Executive agent
- Approval policy
- Data domains
- Success metrics

## Department Template

```yaml
department_id: engineering
name: Engineering
mission: Build and maintain approved website capabilities
manager_agent: engineering_manager
data_scopes:
  - source_repository
  - technical_documentation
workflows:
  - website_upgrade_request
metrics:
  - deployment_success_rate
  - escaped_defects
  - mean_time_to_recovery
```

## Agent Template

```yaml
agent_id: unique_id
name: Human-readable name
department: department_id
purpose: Single accountable purpose
reports_to: agent_id_or_human
model_profile: model_profile_id
skills: []
allowed_tools: []
denied_tools: []
data_scopes: []
memory_scope: none|session|user|department|company
approval_required_for: []
escalation_to: []
risk_level: low|medium|high|critical
status: draft|testing|approved|disabled
```

## Recommended Initial Roles

- Human Owner
- CEO or General Manager Agent
- Operations Manager Agent
- Product Manager Agent
- Engineering Manager Agent
- Software Engineer Agent
- QA Agent
- Security Reviewer Agent
- Knowledge Manager Agent
- Customer Support Agent

Only create roles required by actual workflows.
