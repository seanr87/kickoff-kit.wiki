Ready to start using the kickoff-kit toolbox? Follow these steps to clone Kickoff-Kit into the MAIgnus_CAIrlsen repository folder.

_This guide uses my MAIgnus_CAIrlsen Repository as an example._

## Prerequisites
- Ensure git is installed on your machine.
- You must have internet access.

## Instructions

1. Open Command Prompt or PowerShell.

2. Navigate to your MAIgnus_CAIrlsen folder:

   Command:
   ```
   cd C:\Users\seanr\MAIgnus_CAIrlsen
   ```

3. Clone the kickoff-kit repository inside this folder:

    Command:
    ```
    git clone https://github.com/seanr87/kickoff-kit.git
    ```


4. Result:
    A new kickoff-kit folder will appear inside C:\Users\seanr\MAIgnus_CAIrlsen.

    Folder structure:
    ```
    MAIgnus_CAIrlsen/
    ├── data/
    ├── images/
    ├── kickoff-kit/   <-- [new]
    ├── logs/
    ├── reports/
    ├── src/
    ├── config.yaml
    ├── secrets.yaml
    └── README.md
    ```

5. You're ready!
    You can now run kickoff-kit functions like pruner.py from inside the new folder.

    ## Example: Run Pruner

    Navigate to the pruner folder:
    ```
    cd kickoff-kit/pruner
    ```

    Run pruner.py:
    ```
    python pruner.py
    ```

---
✅ That's it!


