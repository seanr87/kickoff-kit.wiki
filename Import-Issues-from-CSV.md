# Import Issues from CSV

This tool lets you import GitHub Issues with custom metadata from a structured CSV file.

## Prerequisites

1. You must have already:
   - Created a GitHub repository
   - Created a GitHub Project board using `create_project.py`
   - Filled out `config.yaml`, `secrets.yaml`, and `ids.yaml`

2. Your CSV file must follow the format outlined in [Sample-CSV-Formats](Sample-CSV-Formats.md)

## Steps

1. Place your issue CSV in the path defined in `config.yaml` under `import_issues.issue_csv_path`
2. Run the import script:

```bash
python scripts/import_issues/import_issues.py
```

3. The script will:
   - Read your issues
   - Create them in the repository
   - Add them to the GitHub Project
   - Assign values for any custom fields (if the values are present in the CSV)
   - Link MVP issues to the Prototype milestone

## Tips

- If an issue fails to create, you will receive a clear log message.
- Only fields created in the GitHub Project (and listed in `ids.yaml`) will be processed.
- You can add new custom fields in `config.yaml` → rerun `create_project.py` to update your board.

