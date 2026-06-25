<!-- #ZEROPS_EXTRACT_START:intro# -->
Full production: a 3-node PostgreSQL cluster with automatic failover and a read replica, on dedicated CPU. Relational data is highly available; Convex's files and search indexes live on a durable HA shared-storage volume; the backend runs on dedicated CPU and SERIOUS core services. The Convex backend itself stays single-writer (one container) — high availability is in the database and storage tiers. Use for customer-facing production.
<!-- #ZEROPS_EXTRACT_END:intro# -->
