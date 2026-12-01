# FreshRSS on CloudNativePG

## Status

accepted

## Context

FreshRSS is the first workload on the cluster whose data outlives a rebuild by
design: the feed list, the read state, the starred articles. Where that data
lives is a storage decision before it is an application one.

The image's default is SQLite: one file under `/var/www/FreshRSS/data`, written
by the web pod and — on this cluster — by a second process, the feed-refresh
CronJob running `actualize_script.php` as www-data. The cluster's default
StorageClass is `nfs-client`, which ADR-0006 accepted for PostgreSQL after
ADR-0004 rejected it for Prometheus's mmap'd blocks.

SQLite's own documentation names NFS a configuration in which file locking
malfunctions. Two writers on one database file is precisely the case those
locks exist to protect, and the failure would be invisible until the day it
corrupts the articles — the only data this deployment exists to keep.

## Considered Options

**SQLite on an `nfs-client` PVC.** Zero new moving parts; the image works out
of the box. The lock problem is the reason not to: the deployment would sit
on the one combination of filesystem and access pattern the SQLite
documentation rules out.

**SQLite on a local PV.** The Prometheus precedent (ADR-0004) shows the
mechanism: a `local` PV pinned to one node. It trades the lock problem for a
placement one — the data survives a rebuild only if that exact node does, and
the NFS export, which already carries the cluster's state, gets skipped for
the one application whose state is the point.

**PostgreSQL on CloudNativePG.** The operator already runs, its storage is
already watched in Grafana, and the managed-role pattern has a precedent in
t0's read-only role (ADR-0008). The application becomes one more client of an
existing database, which is what it is anyway.

## Decision

FreshRSS stores its articles in the cluster's PostgreSQL, in a `freshrss`
database owned by a `freshrss` login role. The postgres role declares the
managed role in the Cluster spec; the freshrss role creates the database,
because the operator manages roles but not databases. The application's PVC
keeps only what cannot live in a database — configuration, users, favicons.

## Consequences

The application survives any pod or node being rebuilt, and its data travels
with the PostgreSQL cluster's storage: one backup story, one filesystem to
watch, both already in place.

The database creation is imperative, not declarative — a `psql` task guarded by
a read of `pg_database`, outside the Cluster spec the operator reconciles.
Deleting the Cluster and replaying `site.yml` recreates the role from the spec
and the database from the task; neither is ever represented in one place.

The install is unattended (`FRESHRSS_INSTALL`, `FRESHRSS_USER`, read on first
boot only), so the rebuild criterion — `site.yml` with no manual steps — holds
for an application that ships a web installer. The cost: the bootstrap values
live in the vault and are consumed once. Rotating them later changes the
bootstrap Secret but not a running instance, whose credentials live in its
own configuration.
