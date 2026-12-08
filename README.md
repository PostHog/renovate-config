# renovate-config

The Renovate settings that every PostHog repository shares.

## Use it

Put the preset first in the repository's Renovate config, then add the repository's own rules:

```json5
{
  extends: ['github>PostHog/renovate-config'],
}
```

A repository that runs Renovate from its own workflow puts the same entry in `extends`, not `globalExtends`.
Renovate resolves `globalExtends` before it has the platform token.

## What it sets

- Extends `config:best-practices`.
- Every update waits 7 days after its release, security fixes included. During that time a registry can pull a malicious release.
  Some sources publish no release dates: Docker registries other than Docker Hub, deb, git refs and git tags. Their updates open without the wait.
  A custom datasource publishes no dates either. Exempt it in the repository config with `minimumReleaseAgeBehaviour: 'timestamp-optional'`, or Renovate holds its updates forever.
  To take an urgent fix sooner, open the PR by hand.
- Renovate reads the OSV advisory database and opens a PR for each fix. Security PRs get the `security` label.
  A repository that sets `vulnerabilityAlerts.enabled: false` must also set `osvVulnerabilityAlerts: false`.
  Otherwise Renovate disables every package that has an advisory, and those packages get no updates at all.
- A major update opens only after a person approves it on the Dependency Dashboard.

## Change it

A change here reaches every repository on its next Renovate run. CI checks the preset with `renovate-config-validator`.
