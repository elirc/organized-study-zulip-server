# Interview Prep From This Repo

## Language/runtime questions

- Why would a large Python codebase use `mypy` and typed endpoint parsing?
- What problem does `transaction.on_commit` solve?

Junior answer: names the feature.  
Mid-level answer: explains the failure mode it prevents.  
Senior answer: connects it to compatibility, rollback, and review risk.

## Framework questions

- Why keep Django views thin?
- Why separate Django writes from Tornado event delivery?

## Debugging questions

- A message appears twice. Where do you look first?
- A public-stream spectator page loads stale data. What layers could be involved?

## System design questions

- How would you evolve the event payload contract safely?
- How would you reduce complexity in the message-send path without breaking clients?

