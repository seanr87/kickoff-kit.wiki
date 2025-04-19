# Create a Project and Metadata Fields

This guide helps you create a GitHub Project, a milestone, and custom fields — all from the terminal.

## Prerequisites

- You’ve already created a GitHub repository using [this guide](Create-a-Repo-From-Terminal.md)
- You’ve filled out `config.yaml` with basic repo and project settings
- You’ve created `secrets.yaml` with your GitHub token

## Step-by-Step

1. Make sure your configuration files are in place:
    - `config.yaml` must contain a `create_project` section
    - `secrets.yaml` must contain your GitHub personal access token

2. Run the script:

```bash
python scripts/create_project/create_project.py
```

This script will:

- Create a milestone (`Prototype`)

- Create a release (`v1`)

- Create a GitHub Project

- Link it to your repo

- Add your custom metadata fields (start date, end date, workstream, mvp, dependencies)

✅ The script will log all steps and save internal IDs to ids.yaml