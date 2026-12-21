---
'@tanstack/ai-harness': patch
---

Coalesce scheduled stream delta flushes in `SharedLog` until the write queue is ready, so a log store slower than `bufferStreamWriteMs` does not build up a backlog of small appends.
