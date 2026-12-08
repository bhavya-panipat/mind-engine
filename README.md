# mind-engine

**AI memory that can always say where a memory came from.**

When an AI system remembers something about a person or about its own past work, you usually
cannot ask it *why* it believes that, or *who* said it. mind-engine is a memory layer built around
that question. Every memory it keeps must point back to the exact words it came from. If it cannot
cite a source, it does not remember the thing.

## Approach

- **Provenance is enforced in the database, not by convention.** The schema refuses a memory that
  has no supporting source, so an unsourced claim cannot be stored by mistake.
- **It is evaluated against answer keys written before the runs.** Test data and expected answers are
  fixed and committed before the system is run on them, and they are never edited to match its
  output.

## Status

In progress. A private research project; the code is not public yet.
