# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for kiki-ki's repositories.

## Usage

Install the Mend Renovate app on the repository and add `.github/renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>kiki-ki/renovate-config"]
}
```

The preset automerges minor and patch updates, so the repository must require its CI checks in branch protection.

## Notes

- Lock file maintenance is off because in mise it bumps every tool, majors included, in one PR. mise tools set to `latest` are still updated one by one through `mise.lock`.
