# setup-kody

GitHub Action that installs the [Kody CLI](https://www.npmjs.com/package/@kodycodes/cli)
and signs the job in as a Kody agent profile. It uses the job's short-lived
GitHub OIDC token, so the workflow stores no Kody token.

The CLI sends the GitHub ID token to Kody (an RFC 8693 token exchange). Kody
checks the signature against GitHub's keys, the audience, and the profile's
trust rule, then returns a short-lived token for that profile. Later `kody`
commands in the job use it, with the profile's grants and audit. When it
expires, the CLI asks GitHub for a fresh ID token and exchanges again.

## Before you start

1. The org must have CI OIDC exchange turned on.
2. Add a trust rule to the agent profile. Match on numeric ids, for example
   `repository_id` and `repository_owner_id`, plus `ref` or `environment`.
   Pull request runs are refused. See the
   [CI OIDC guide](https://kody.codes/docs/ci-oidc).

## Usage

```yaml
jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v4
      - uses: kody-hq/setup-kody@v1
        with:
          org: your-org
          profile: release-bot
      - run: kody execute --org your-org --code 'export default () => "hello"'
```

## Inputs

| Input      | Required | Default  | Description                                              |
| ---------- | -------- | -------- | -------------------------------------------------------- |
| `org`      | yes      |          | Kody org slug the profile belongs to.                    |
| `profile`  | yes      |          | Agent profile name or id.                                |
| `version`  | no       | `latest` | `@kodycodes/cli` version to install.                     |
| `api-url`  | no       |          | Kody API origin, for non-default deployments.            |
| `audience` | no       |          | OIDC audience. The default names Kody and the org.       |

## Outputs

| Output       | Description                          |
| ------------ | ------------------------------------ |
| `token-id`   | Id of the profile token Kody issued. |
| `expires-at` | When that token expires.             |

## Without this action

```yaml
- run: npx @kodycodes/cli auth oidc --org your-org --profile release-bot
```

## License

MIT
