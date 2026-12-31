# PGSQL Service

> Service, proxy, routing, and load balancing for PGSQL cluster

---

LLMS index: [llms.txt](/llms.txt)

---

> Service, proxy, routing, and load balancing for PGSQL cluster: [Demo](https://demo.pigsty.io/ui/d/pgsql-service)

PGSQL Service focuses on service endpoints, proxy routing, and load balancing status for a PostgreSQL cluster.

Compare sessions and `UP` routes per service across all proxies, then inspect the selected service by proxy or backend. Each proxy can report an available route to the same backend, so the route count can exceed the number of backend instances.

[![pgsql-service](/img/panel/pgsql-service.webp)](https://demo.pigsty.io/ui/d/pgsql-service)
