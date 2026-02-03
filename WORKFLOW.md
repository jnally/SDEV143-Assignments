# My Git/GitHub Workflow

## Command Line Workflow Steps:
1.  **Create/Clone:** I start by creating a repository on GitHub and cloning it to my local machine.
2.  **Edit:** I make changes to files (adding assignments, updating code) locally.
3.  **Stage:** I use `git add` to stage my changes.
4.  **Commit:** I use `git commit` with clear, descriptive messages to save snapshots of my work.
5.  **Push:** I use `git push` to upload my changes to the remote GitHub repository.

## Web Interface Workflow Steps for File Uploads:
For assignments requiring direct file uploads via the browser, I follow these steps:
1.  **Navigate:** Go to the main page of the repository on GitHub.
2.  **Select:** Click the **Add file** dropdown button in the file list header and select **Upload files**.
3.  **Upload:** Drag and drop the required files into the gray upload box (or click "choose your files" to browse).
4.  **Commit:**
    * Enter a descriptive **Commit message** (e.g., "Add initial assignment files").
    * Ensure "Commit directly to the main branch" is selected.
    * Click the green **Commit changes** button

## Branching Strategy
* I will generally work on the `main` (or `master`) branch for simple assignments.
* For complex features, I will use `git switch -c [feature-name]` to isolate my work before merging.