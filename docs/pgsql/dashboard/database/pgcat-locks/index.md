# PGCAT Locks

> Activity and lock wait info from database catalog

---

LLMS index: [llms.txt](/llms.txt)

---

> Activity and lock wait info: [Demo](https://demo.pigsty.io/ui/d/pgcat-locks)

PGCAT Locks shows active sessions and lock wait information from the database catalog.

In the lock table, `Block By` lists processes blocking the current session. `Block N` counts sessions blocked by it. The latest 100 wait samples and the one-second sample counts cover the entire instance. The history has no database identifier, so query links search only the selected database.

[![pgcat-locks](/img/panel/pgcat-locks.webp)](https://demo.pigsty.io/ui/d/pgcat-locks)
