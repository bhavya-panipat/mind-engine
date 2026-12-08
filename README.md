# mind-engine

*A showcase of a private project. The code isn't public yet.*

## The problem

When an AI system remembers something about a person or about its own past work, you usually
cannot ask it *why* it believes that, or *who* said it.

## The approach

- **Every memory must cite its source.** Each one points back to the exact words it came from. If
  the system cannot cite a source, it does not keep the memory.
- **This rule is enforced in the database.** The schema refuses a memory with no supporting source,
  so an unsourced claim cannot be stored by mistake.
- **Answer keys are written before the runs.** Test data and expected answers are fixed and
  committed before the system runs on them, and they are never edited to match its output.
