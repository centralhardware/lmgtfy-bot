# lmgtfy-bot

A Telegram inline bot. Type `@<bot> <query>` in any chat and pick a result: it posts the query as a
link to letmegooglethat.com, googlethatforyou.com, lmgtfy.app, Google or Stack Overflow. An empty
query offers canned replies (¯\\\_(ツ)\_/¯, nometa.xyz, "how to ask a good question", "use pastebin").

## How it runs

A single Rust binary (teloxide), built into a Docker image by `.github/workflows/build.yml` and
pushed to `ghcr.io/centralhardware/lmgtfy-bot`. Every 30 s it calls `getMe` and touches
`/tmp/health`; the container health check reads that file's age.

## Configuration

| Variable | Required | Meaning |
|---|---|---|
| `TELOXIDE_TOKEN` | yes | Bot API token |
| `BOT_NAME` | no | Bot name used in logs |
| `CLICKHOUSE_URL` | no | Enables logging of every inline query to ClickHouse |
| `CLICKHOUSE_USER`, `CLICKHOUSE_PASSWORD` | with `CLICKHOUSE_URL` | ClickHouse credentials |
| `RUST_LOG` | no | Log level |

## License

AGPL-3.0, see [LICENSE](LICENSE).
