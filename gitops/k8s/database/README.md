# PostgreSQL on Kubernetes --- Deployment Flow

This guide shows how our Boutique database is deployed using a
**StatefulSet**, persistent storage, a **Service**, and a **Job** that
runs the SQL initialization file.

## Big picture

``` text
                 GitOps manifests
                        |
                        v
              Kubernetes / Argo CD
                        |
          +-------------+-------------+
          |                           |
          v                           v
   PostgreSQL StatefulSet       SQL ConfigMap
          |                     (from .sql file)
          v                           |
     PostgreSQL Pod                  v
          |                    Restore Job
          |                           |
          v                           v
    PVC  --->  PV / EBS  <------ connects through
          |                    PostgreSQL Service
          |                           |
          +---------------------------+
                                      v
                           SQL runs inside PostgreSQL
                                      |
                                      v
                         Schemas / tables / data ready
```

## Steps to deploy the database

1.  **Create the namespace and Secret**\
    Create the `boutique` namespace and provide database credentials
    through a Kubernetes Secret. Keep real credentials out of Git.

2.  **Create the PostgreSQL Service**\
    The headless Service gives the StatefulSet a stable network
    identity. Other Pods and the restore Job can use its DNS name
    instead of relying on a changing Pod IP.

3.  **Deploy the StatefulSet**\
    The StatefulSet creates the PostgreSQL Pod (`boutique-postgres-0`)
    and requests persistent storage through `volumeClaimTemplates`.

4.  **Attach persistent storage**\
    Kubernetes creates a PVC from the template. The PVC binds to a PV
    (for example, an AWS EBS volume when the EBS CSI driver and
    StorageClass are configured). The Pod mounts it at
    `/var/lib/postgresql/data`. `PGDATA` points PostgreSQL to
    `/var/lib/postgresql/data/pgdata` for its database files.

5.  **Wait for PostgreSQL to become ready**\
    Check that the PVC is `Bound` and the PostgreSQL Pod is `Ready`. The
    restore Job should also include a readiness wait/retry so it does
    not try to connect too early.

6.  **Make the SQL file available**\
    Kustomize's `configMapGenerator` can package `boutique_full.sql`
    into a ConfigMap. The restore Job mounts that ConfigMap as a file.

7.  **Run the restore Job**\
    The Job connects to PostgreSQL through the Service DNS name, uses
    the credentials from the Secret, and runs the SQL file with `psql`.
    This is where the database schemas, tables, and any seed data in the
    SQL file are created.

8.  **Verify the result**\
    Check the StatefulSet Pod, PVC, Job status, and Job logs. Confirm
    the expected database objects exist before deploying backend
    services that depend on them.

## What happens if the PostgreSQL Pod is replaced?

The StatefulSet recreates the Pod with the same ordinal identity
(`boutique-postgres-0`). Its existing PVC is reused, so the replacement
Pod mounts the same persistent volume and can access the existing
database files.

**Deleting/restarting the Pod is not the same as deleting its PVC or the
underlying volume.** Do not delete the PVC to restart PostgreSQL.
Persistent storage is not a backup, so production databases still need
backups.

## Responsibilities at a glance

  -----------------------------------------------------------------------
  Resource / file                     Responsibility
  ----------------------------------- -----------------------------------
  `statefulset.yml`                   Runs PostgreSQL and requests a PVC

  `service.yml`                       Provides stable DNS/network access
                                      to PostgreSQL

  `volumeClaimTemplates`              Creates a PVC for the StatefulSet
                                      Pod

  PV / EBS                            Holds database files persistently

  `secrets.yml`                       Supplies database credentials (keep
                                      real values private)

  `boutique_full.sql`                 Contains SQL initialization
                                      instructions

  ConfigMap / `configMapGenerator`    Makes the SQL file available inside
                                      the cluster

  `restore-job.yml`                   Connects to PostgreSQL and executes
                                      the SQL file

  `kustomization.yml`                 Includes the resources and
                                      generated ConfigMap in the GitOps
                                      application
  -----------------------------------------------------------------------

## Important GitOps check

Argo CD can deploy only the resources rendered by the Kustomize
configuration. Before deployment, make sure `kustomization.yml` includes
the restore Job and that the SQL ConfigMap is generated or included
exactly once. Avoid defining two ConfigMaps with the same name. Also
verify that the Job mounts the ConfigMap key and uses the correct
PostgreSQL Service name and Secret keys.
