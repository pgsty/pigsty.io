# PGSQL Persist

> Persistence metrics - WAL, XID, checkpoint, archive, IO

---

LLMS index: [llms.txt](/llms.txt)

---

> Persistence metrics for PGSQL instance: [Demo](https://demo.pigsty.io/ui/d/pgsql-persist)

PGSQL Persist focuses on persistence-related metrics: WAL generation, XID consumption, checkpoints, archiving, and I/O patterns.

`Buffer Allocation Rate` shows bytes of buffers allocated per second over the last minute. It uses the instance’s block size and falls back to 8192 bytes when the block size metric is unavailable.

[![pgsql-persist](/img/panel/pgsql-persist.webp)](https://demo.pigsty.io/ui/d/pgsql-persist)
