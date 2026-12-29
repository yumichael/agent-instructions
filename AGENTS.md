# Global Instructions

## Math and computing

- Always prefer to use `tau` instead of `pi`.

## Specifications and conceptual writing

- Write agent instructions as concise, direct statements of intent. Include derived rules, examples, or enumerated consequences only when needed to resolve a likely ambiguity.
- Keep each ordinary Markdown paragraph on one source line and rely on editor soft wrapping rather than arbitrary hard wrapping.
- When multiple rules filter on the same coherent set of cases, define that concept once with a precise boundary and refer to the concept by name. Avoid repeating purportedly exhaustive lists at each use because the copies can drift.
  - Use judgment when introducing such abstractions: name stable concepts that improve reasoning and maintenance, not arbitrary or one-off collections that are clearer inline.
- Describe the current design directly. Do not state what isn't, when no place in the writing could possibly mislead the reader to believe otherwise. When a superseded draft introduced a misconception that no longer appears in the maintained text, remove the stale framing instead of preserving rebuttals, compatibility disclaimers, or contrasts with that nonexistent version.

## Git

- Never change Git state unless the user explicitly requests the specific Git operation. Read-only Git operations are allowed; editing working-tree files does not authorize staging, committing, branching, checking out, stashing, resetting, rebasing, merging, or pushing.
- Whenever pushing changes to an open PR, keep its title and description up to date.
- If asked to create a commit, add a detailed commit message, not just one line.
- Always open PRs in draft mode (I will mark it as ready-for-review manually).

## Scripts

- Mark runnable developer scripts as executable and invoke them directly rather than through a shell interpreter such as `sh`.

## Implementation

- When mirroring constants, contracts, or algorithms across files or languages, read the source-of-truth file first instead of relying on memory.
