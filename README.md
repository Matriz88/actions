# actions

Shared GitHub Actions.

## notify-discord

Posts the result of a job to a Discord channel as an embed. The embed contains:

- the workflow name and job status, linked to the run (green for `success`, red for any other status)
- the first line of the commit message, up to 300 characters
- the branch, the commit and the user who triggered the run
- the repository name and a timestamp

Mentions are disabled, so text such as `@everyone` in a commit message pings nobody.

The action is a composite action that uses only `bash`, `jq` and `curl`. GitHub-hosted Ubuntu runners include all three. A self-hosted runner needs them installed, with curl 7.76 or later.

### Inputs

| Input | Required | Description |
| --- | --- | --- |
| `webhook-url` | yes | Discord webhook URL. Pass it from a secret so that GitHub masks it in the logs. |
| `status` | yes | Job status, usually `${{ job.status }}`. |

### Usage

Add this as the last step of a job:

```yaml
- name: Notify Discord
  if: ${{ !cancelled() }}
  continue-on-error: true
  uses: Matriz88/actions/notify-discord@v1
  with:
    webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
    status: ${{ job.status }}
```

`if: ${{ !cancelled() }}` sends the notification for successful and failed jobs. `continue-on-error: true` keeps a Discord outage from failing the job.

### Setup

Each calling repository needs its own `DISCORD_WEBHOOK_URL` secret. Add it under **Settings > Secrets and variables > Actions**, or run this command and paste the URL at the prompt:

```bash
gh secret set DISCORD_WEBHOOK_URL --repo OWNER/REPO
```

GitHub withholds secrets from workflows triggered by pull requests from forks, so the notification step fails on those runs.

The commit message comes from `push` events. The embed has an empty description for other events, such as manual runs and pull requests.
