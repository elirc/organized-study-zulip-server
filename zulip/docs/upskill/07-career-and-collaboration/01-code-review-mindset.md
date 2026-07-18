# Code Review Mindset

## Review layers

1. Does it work?
2. Is it correct under real permissions/data/concurrency?
3. Will it stay correct?
4. Does it fit Zulip's patterns?
5. Is it kind to the next maintainer?

## Repo-specific review checklist

- If it touches `zerver/actions/message_send.py`, did it preserve commit-safe side effects?
- If it touches `zerver/lib/events.py`, did it consider event evolution and payload growth?
- If it touches uploads, did it review attachment authorization?
- If it touches public API vocabulary, did it preserve compatibility aliases?

## Good review comment examples

> I think this moves a permission check from a server-enforced path to a client-enforced path. Can we keep the backend as the source of truth here?

> This looks simpler locally, but it seems to bypass `on_commit` and could let clients observe rolled-back state. Was that intentional?

