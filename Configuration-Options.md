# Configuration File Reference

This page explains how to configure the `config.yaml` file for Kickoff Kit. Each section of the YAML file controls a specific automation function.

---

## `create_project`

Defines parameters for creating a GitHub Project, milestone, release, and custom fields.

```yaml
create_project:
  project_title: Kickoff Kit Tasks
  project_description: Project board for automation and task tracking
  milestone_title: Prototype
  release_tag: v1
  release_name: Version 1
  release_description: Initial prototype milestone
  repo: your-username/your-repo-name
  custom_fields:
    - name: start date
      type: text
    - name: end date
      type: text
    - name: workstream
      type: single_select
      options:
        - Core
        - LLM
        - GitHub
        - Logging
    - name: mvp
      type: single_select
      options:
        - Yes
        - No
    - name: dependencies
      type: text
```

---

## `import_issues`

Defines the path to the CSV file used to import issues into your GitHub Project.

```yaml
import_issues:
  issue_csv_path: scripts/import_issues/issues.csv
```

---

## `secrets.yaml`

For security, GitHub tokens are stored in a separate file:

```yaml
github_token: ghp_yourGitHubTokenHere
```

**⚠️ Never commit `secrets.yaml` to a public repository.**