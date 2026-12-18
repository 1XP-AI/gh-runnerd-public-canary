# gh-runnerd-public-canary

Dedicated public test repository for G01. Development and canonical worker source
remain in [`1XP-AI/gh-runnerd`](https://github.com/1XP-AI/gh-runnerd).

This repository contains a manual `workflow_dispatch` caller and a reusable
`workflow_call` worker. The caller job is fail-closed unless `main` is
protected, `G01_PUBLIC_CALLER_SHA` matches the caller commit, and the expected
actor starts the first attempt. Runner-group and required-reviewer environment
settings are separate gates. No canary has been dispatched; private-repository
tests are excluded.
