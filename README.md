# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for kiki-ki's repositories.

## Usage

Add `.github/renovate.json` to a repository and install the Mend Renovate app on it:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>kiki-ki/renovate-config"]
}
```

## Policy

- Updates are opened on weekends (Asia/Tokyo), with all minor and patch updates grouped into one PR.
- A release is not proposed until it is 3 days old, so a hijacked release has time to be caught and pulled.
- Minor and patch updates are automerged, so a repository using this preset must require its CI in branch protection. Major updates wait for a manual merge.
- Lock file maintenance is off: in mise it bumps every tool, majors included, in one PR. mise tools pinned to `latest` are still updated one by one through `mise.lock`.

## Validation

CI runs `renovate-config-validator` from the official Renovate image, pinned by digest, so the validator and its dependencies cannot change between runs. Renovate updates that image like any other dependency.
