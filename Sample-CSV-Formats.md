# Sample CSV Formats

This guide provides a downloadable CSV template that demonstrates how to structure your tasks for import into a GitHub Project using the kickoff-kit automation tools.

## 📝 Sample CSV Template

You can download the template here:
[sample_tasks.csv](sample_tasks.csv)

### Expected Columns

Each row in the CSV represents a GitHub Issue. The following columns are expected:

| Column         | Description                                                         |
|----------------|---------------------------------------------------------------------|
| title          | Title of the GitHub Issue                                           |
| body           | Detailed description (optional)                                     |
| assignees      | Comma-separated GitHub usernames to assign (optional)               |
| labels         | Comma-separated labels to apply (optional)                          |
| priority       | Priority level (e.g., High, Medium, Low)                            |
| mvp            | Yes/No - whether the issue is part of the MVP milestone             |
| start date     | Optional metadata field (can be blank if unused)                    |
| end date       | Optional metadata field (can be blank if unused)                    |
| workstream     | Optional custom field (must match one of the configured options)    |
| dependencies   | Optional notes about task dependencies                              |

Ensure values in `workstream` match the options configured in `config.yaml` (e.g., Core, LLM, GitHub, Logging).

