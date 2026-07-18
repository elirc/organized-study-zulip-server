# Framework Mental Models

## Django mental model here

### Concept

Django provides routing, request objects, auth/session plumbing, decorators, ORM, and management commands. Zulip adds its own structure on top: thin views, typed endpoints, and action/lib layers.

### Code

- Request entry and command model: `manage.py:16-150`
- URL routing: `zproject/urls.py:416-422`, `595-610`
- Thin HTTP views: `zerver/views/message_send.py:105-244`
- Permission/method decorators: `zerver/decorator.py:107-131`, `670-784`

### Why this matters

The common junior Django failure mode is to put too much into views because Django makes that easy. Zulip deliberately resists that.

### Sharp edges

- Decorator order matters.
- The codebase keeps compatibility aliases alive longer than a greenfield app would.
- Django ORM objects are not automatically permission-checked.

## Tornado mental model here

Tornado is not the write-path framework. It is the live event delivery surface.

- Queue read endpoint: `zerver/tornado/views.py:140-215`
- Django -> Tornado handoff: `zerver/tornado/django_api.py:240-254`

If you are debugging stale UI state, read Tornado paths. If you are changing business rules for sending, start in Django/action code.

