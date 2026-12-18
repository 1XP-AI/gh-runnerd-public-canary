# gh-runnerd-public-canary

Dedicated public test repository for G01. Development and canonical worker source
remain in [`1XP-AI/gh-runnerd`](https://github.com/1XP-AI/gh-runnerd).

The reusable worker in `.github/workflows/canary-public-runner.yml` accepts only
`workflow_call`; this repository currently has no caller workflow, runner
configuration, or dispatched canary. Private-repository tests are excluded.
