# Security policy

A security report here is about shipped code: a way to make the crate corrupt memory it confines,
spend unbounded resources, or verify a property that does not hold. Report through GitHub's
private vulnerability reporting, which this repository has enabled. What you get back is a real
person reading the report, not a triage queue.

Two facts about how this code is written are worth knowing before you read it. Most of it was
written by AI agents working in parallel, with one human reviewing the design and the
outcomes. And the exclusion and ordering the crate claims rest on the five loom models in the tree
and the one falsification patch that shows what turns a model red; a report that contradicts a model
is also a bug in the model, and both halves are interesting.

## Supported versions

Before the first release there is no released version: the crate sets `publish = false` and carries
no tag, so use a commit of `main` and report a security problem against it. After the first release,
the newest release is supported, and a fix lands as a new version you can take. Dependabot proposes
the crate's dependencies weekly, 7 days after each release and a security fix at once.
