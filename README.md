# GitLab Mirror

A GitHub Actions workflow that mirrors pushes from a GitHub repository to a GitLab repository. It pushes branches and tags to GitLab whenever a branch or tag is pushed to GitHub, and can also be started manually.

## How it works

The workflow in `.github/workflows/mirror.yml` checks out the GitHub repository with its full history, configures the GitLab repository as a remote, and pushes branches and tags. GitHub remains the source; changes made directly in GitLab are not copied back to GitHub.

> **Important:** The workflow uses `git push --force` and `--prune`. GitLab branches and tags can be overwritten by GitHub, and branches removed from GitHub can be pruned from GitLab. Use a dedicated GitLab destination repository and do not make independent changes there unless you understand this behavior.

## Set up the mirror in your repository

### 1. Create or choose a GitLab destination project

Create a GitLab project to receive the mirror, or choose an existing project. Copy its HTTPS clone URL. It should look like:

```text
https://gitlab.com/<namespace>/<project>.git
```

The GitLab project can be empty. Ensure the account or token you use has permission to push to it.

### 2. Create a GitLab access token

Create a personal access token in GitLab, or a project access token for the destination project if you prefer to limit the token to that project.

- For a personal access token, open your GitLab avatar menu and go to **Edit profile → Access tokens** (the exact menu wording may vary).
- For a project access token, open the destination project and go to **Settings → Access tokens**.
- Give the token a descriptive name, set an expiry date, and grant the **`write_repository`** scope. Use the least-privileged token and role that can push to the destination project.
- Create the token and copy it immediately. GitLab generally shows the token value only once. Treat it like a password; do not put it in the workflow file or commit it to the repository.

### 3. Add the token as a GitHub Actions secret

In the GitHub repository that you want to mirror:

1. Open **Settings → Secrets and variables → Actions**.
2. Select **New repository secret**.
3. Set the name to `GITLAB_TOKEN` (the workflow expects this exact name).
4. Paste the GitLab token as the secret value and save it.

Use a repository secret for a single repository. If you use an organization secret instead, make it available to this repository. Do not add the token as a plain Actions variable; it must be stored as a secret.

### 4. Add the workflow to the GitHub repository

Copy `.github/workflows/mirror.yml` from this repository into the same path in your GitHub repository:

```text
.github/workflows/mirror.yml
```

In that file, replace the placeholder `<gitlab-repo.git>` in the **Configure GitLab remote** step with the namespace and project path from your GitLab HTTPS clone URL. For example, if the clone URL is `https://gitlab.com/acme/docs.git`, configure the remote as:

```yaml
      - name: Configure GitLab remote
        run: |
          git remote add gitlab https://oauth2:${{ secrets.GITLAB_TOKEN }}@gitlab.com/acme/docs.git
```

Do not include the token in this URL; the workflow injects it from the `GITLAB_TOKEN` secret. Keep the secret reference intact.

### 5. Enable Actions and verify the first run

Make sure GitHub Actions are enabled for the repository. Push a commit to a branch, or push a tag, to trigger the workflow. You can also run it manually from the repository's **Actions** tab by selecting **Mirror to GitLab** and choosing **Run workflow**.

Open the workflow run in **Actions** and check its logs. A successful run should show the branch and tag pushes completing. Then check the GitLab project to confirm the refs are present.

## Workflow behavior

- Runs on pushes to any branch and on pushed tags.
- Supports manual runs through `workflow_dispatch`.
- Fetches full Git history (`fetch-depth: 0`) so branches and tags can be pushed.
- Pushes branches with pruning and force, and pushes tags with force.
- Serializes runs using a concurrency group so overlapping mirror jobs do not run at the same time.

## Troubleshooting

- **Authentication or permission error:** Check that the secret is named `GITLAB_TOKEN`, that its value is valid and unexpired, and that its scope and GitLab role allow pushing to the destination project.
- **Repository not found:** Verify the GitLab namespace/project path in the remote URL and confirm that the token can access the project.
- **Workflow does not start:** Confirm that the file is under `.github/workflows/`, Actions are enabled, and a branch or tag push occurred (or use the manual trigger).
- **Changes are missing:** Check whether the push was to a branch/tag covered by the workflow and inspect the Actions run logs for the Git push step.

## Security

The GitLab token is available to the workflow as a secret. Only use this workflow in repositories where you trust the code and workflow changes, since anyone able to change and run workflow code may be able to expose credentials. Rotate or revoke the token in GitLab if it is accidentally disclosed.
