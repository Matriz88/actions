# notify-discord

Posts the job result to a Discord channel as an embed.

## Usage

Add as the last step of a job:

```yaml
- name: Notify Discord
  if: ${{ !cancelled() }}
  continue-on-error: true
  uses: Matriz88/actions/notify-discord@v1
  with:
    webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
    status: ${{ job.status }}
```

Each calling repository needs its own `DISCORD_WEBHOOK_URL` secret.

## Inputs

| Input | Required | Description |
| --- | --- | --- |
| `webhook-url` | yes | Discord webhook URL |
| `status` | yes | Job status, usually `${{ job.status }}` |
