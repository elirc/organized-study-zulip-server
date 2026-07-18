# Security Checklist

## Repo-specific risks

| Risk | Where to inspect |
| --- | --- |
| Authorization bypass on attachments | `zerver/lib/attachments.py:96-155` |
| Information leak in auth errors | `zerver/views/auth.py:1093-1097` |
| Public/spectator overexposure | `zerver/views/events_register.py:77-101` |
| Server-only permission assumptions pushed into UI | `zerver/views/streams.py:730-736`, `zerver/decorator.py:670-784` |
| CSRF/session handling | `web/src/channel.ts:131-142`, auth views with `@csrf_exempt` |
| Unsafe side effects before commit | `zerver/lib/queue.py:465-466` |

## Pre-merge checklist

- Is the permission check server-side?
- Could this leak cross-realm or cross-user existence?
- Does any file access path rely only on client hints?
- Are public/spectator users getting only what they should?
- Does the change expand a long-lived public API or event contract?

