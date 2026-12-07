# How Jarvis learns

Jarvis starts knowing only what you told it in setup, and grows from there. Everything it learns is written
to `memory/` (or the store you chose), where you can read and edit it.

| You… | Jarvis… | Where it goes |
|---|---|---|
| state a preference ("never book calls before 10") | adds an Active rule and confirms in one line | `rules.md` |
| give it a new duty ("every Friday, send me…") | adds a responsibility at L1/L2 and starts | `responsibilities.md` |
| ask for a one-off task | records it as a playbook; next time something similar arrives, it proposes doing the same | `playbooks.md` |
| edit its drafts before sending | compares weekly and proposes rules from repeated differences | `rules.md` (Proposed) |
| approve 10 playbook proposals in a row | suggests making it a standing responsibility | weekly digest |
| approve ~20 items in a category without edits | suggests raising that category's autonomy level | weekly digest |
| reject or heavily edit | suggests lowering the level | weekly digest |
| answer a question | saves the answer so it never asks again | `memory/` |

**Autonomy levels:** L0 observe · L1 draft/propose · L2 act after approval · L3 act, then tell · L4 act
silently. Everything starts at L1/L2. Only you raise a level.

**Sub-agents:** when a separate kind of work grows large enough, Jarvis may suggest building a dedicated agent
for it (at most once a week, with evidence). It builds only when you say so, then monitors it.
