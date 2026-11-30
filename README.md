# wisp_addon_manager_action
Action code for the wisp addon manager

## Usage
General idea (will expand later)
```yaml
name: Wisp Addon Updater (Manual)

on:
  workflow_call:
    inputs:
      server:
        type: string
      prettyName:
        type: string
      uuid:
        type: string

jobs:
  update-addons:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run Wisp Addon Updater
        uses: CFC-Servers/wisp_addon_manager_action@v1
        with:
          domain: your.wisp.domain
          uuid: ${{ inputs.uuid }}
          name: ${{ inputs.prettyName }}
          token: ${{ secrets.WISP_TOKEN }}
          github-token: ${{ secrets.GH_TOKEN }}
          alert-webhook: ${{ secrets.ALERT_WEBHOOK }}
          failure-webhook: ${{ secrets.FAILURE_WEBHOOK }}
```

You can add secrets to a repository in the settings -> Secrets and variables -> Actions.

## Release chain

`wispjs` -> `wisp_addon_manager` -> `wisp_addon_manager_action`

- **wispjs**: push to `main`, run the [Deploy workflow](https://github.com/CFC-Servers/wispjs/actions/workflows/release.yml) with a version
- **wisp_addon_manager**: bump the `wispjs` version, run `npx tsc`, commit `src/` and `dist/`
- **wisp_addon_manager_action**: run the [Publish workflow](https://github.com/CFC-Servers/wisp_addon_manager_action/actions/workflows/publish.yml) with a tag (it moves `v1`)

