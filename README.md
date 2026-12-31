# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) configuration for Entwining repositories. An agent skill explains how to extend the preset on GitHub or GitLab.

## Group dependency updates

The [preset](default.json) groups version updates in one pull request per repository. It merges automatically only when every update allows it and all checks pass. Breaking updates normally hold the batch for review.

Renovate picks the newest eligible version, so a breaking 0.x minor can supersede a compatible patch. Security alerts and scheduled lock file maintenance stay separate.

## Wait before updating

Renovate proposes updates weekly by default. New releases normally wait seven days. Claude Code and Pi releases wait one day.

## Use the preset

Add the preset to your repository's Renovate configuration:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>Entwining/renovate-config"]
}
```

Changes to this preset reach consumers on their next Renovate run. The [configuration guide](docs/usage.md) covers repository overrides and workflow tool pins.

## Agent skill

The [Renovate skill](skills/renovate/SKILL.md) explains the grouping and automerge policy. It also covers release ages, schedules, and verification with Renovate's rule engine.

Entwining repositories point agents to the skill from `AGENTS.md`. Nothing needs installing. The [skill access instructions](docs/usage.md#agent-skill) also support repositories outside Entwining.
