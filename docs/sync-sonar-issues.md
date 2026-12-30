# SonarQube issue synchronization

The reusable `sync-sonar-issues.yml` workflow mirrors unresolved SonarQube findings to GitHub Issues. Neon stores the mapping for each repository, Sonar project and issue key.

## Configuration

Provide `SONAR_TOKEN` with permission to browse the project and read analysis tasks, and `NEON_DATABASE_URL` with permission to create and update the sync table. The caller needs `contents: read` and `issues: write` permissions. The default host is SonarQube Cloud. Set `host_url` for a self-hosted server.

Call the workflow after a successful default-branch scan. Supply the `ceTaskId` from the scanner's `report-task.txt` as the `ce_task_id` input, and the exact project key as `project_key`. Restrict the call to the default branch. The workflow waits for the task to complete before fetching findings.

```yaml
sync:
  needs: analysis
  if: github.event_name == 'push' && github.ref == format('refs/heads/{0}', github.event.repository.default_branch)
  permissions:
    contents: read
    issues: write
  uses: TransactionProcessing/org-ci-workflows/.github/workflows/sync-sonar-issues.yml@main
  with:
    project_key: ${{ vars.SONAR_PROJECT_KEY }}
    ce_task_id: ${{ needs.analysis.outputs.ce_task_id }}
    dry_run: true
  secrets: inherit
```

Set `dry_run: false` after reviewing the proposed actions. The optional `severities` input accepts comma-separated Sonar severity values. The default includes all unresolved findings.

## Rollout

1. Configure the Sonar project and secrets. Run analysis and verify coverage and quality gates.
2. Run the sync in dry-run mode and inspect its logs.
3. Review existing Codacy tickets and decide which to close or retain. Sonar keys do not match Codacy IDs automatically.
4. Disable the Codacy sync before enabling the Sonar sync to avoid duplicate tickets. Retire Codacy coverage uploads and badges after verification.

The sync uses a separate `sonar_issue_sync` table. It fails without closing tickets if the analysis or issue fetch fails, or if the result exceeds the API pagination limit. Security hotspots are managed separately in Sonar and are not included in this issue sync.
