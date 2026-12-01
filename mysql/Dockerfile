# syntax=docker/dockerfile:1
#
# Two-stage, ETL-shaped build. Exactly one dataset per image.
#
# This is the MySQL counterpart of ../postgres/Dockerfile and keeps the same
# shape: the builder stage runs Extract -> Transform -> Load as three distinct
# RUN steps driven entirely by build args from manifest.yml, and the final
# stage COPYs the assembled init artifacts onto a thin database image. Build
# tools live only in the builder, so the final image never carries them.
#
# Engine note. There is no official Alpine image for Oracle MySQL (the official
# `mysql` image is Oracle Linux / Debian based, and Alpine's own repositories
# ship MariaDB in place of MySQL). To honour the "thin, Alpine-based" goal the
# final stage starts from plain `alpine` and installs MariaDB from the Alpine
# repository, the MySQL drop-in Alpine itself substitutes. The image carries its
# own docker-entrypoint.sh, which honours MYSQL_ROOT_PASSWORD, MYSQL_DATABASE and
# the /docker-entrypoint-initdb.d/*.sql convention the official postgres image
# uses, so the dataset pattern carries over unchanged. A MariaDB fix then needs
# only a rebuild, not a new third-party base image.
#
# The Dockerfile is dataset-agnostic: nothing here names a specific dataset.
# Most datasets are fully described by EXTRACT_URL + SQL_FILES. Datasets with
# bespoke logic plug into the ETL steps without editing this file, via the
# convention-located scripts/<dataset>/{extract,transform,load} hooks (run at
# the matching stage if present, keyed on $DATASET; e.g. moma's CSV staging).
#
# Because each image carries exactly one dataset, the transform step strips any
# database-level DDL (CREATE/DROP DATABASE|SCHEMA, USE) the upstream dump ships
# so every dataset loads into the single ${DATASET} database the load step
# creates -- the MySQL analogue of the postgres `CREATE DATABASE` + `\c` header.
#
# Data Sources.
# Sakila:    https://dev.mysql.com/doc/index-other.html (MySQL's own sample;
#            the original of the Sakila/"DVD store" model that pagila ports to
#            Postgres).
# World:     https://dev.mysql.com/doc/index-other.html (MySQL's canonical world
#            sample: city, country, countrylanguage).
# Chinook:   https://github.com/lerocha/chinook-database (vendor-specific
#            Chinook_MySql.sql release asset).
# Northwind: https://github.com/dalers/mywind (MySQL port of the Microsoft
#            Access Northwind sample).

# ---------------------------------------------------------------------------
# Builder: extract, transform, load.
# ---------------------------------------------------------------------------
FROM alpine:3.24.4 AS builder

ARG DATASET
# One URL or a space-separated list. Dispatched on suffix: *.git is cloned,
# *.tar.gz is streamed through tar, anything else is treated as a list of
# files to fetch individually.
ARG EXTRACT_URL
# Ordered, space-separated paths (relative to the build dir) cat'd into the
# init script after extract/transform.
ARG SQL_FILES
# apk packages beyond the shared set.
ARG EXTRA_PREREQS

WORKDIR /tmp/build
# Per-dataset ETL hooks, located by convention as scripts/<dataset>/<step>
# (extract|transform|load) and executed at the matching stage below if present.
# Hooks are extensionless and run via their shebang, so a hook may be written in
# any language whose interpreter is in the builder (bash always; others via
# EXTRA_PREREQS).
COPY scripts/ /usr/local/lib/scripts/

# Resilient download options shared by the extract step and any dataset extract
# hook (inherited via the environment). Upstreams (archive.org, GitHub release
# assets, ftp.postgresql.org) return transient 5xx/429s under load; retry with
# backoff so a momentary hiccup doesn't fail the whole build. GNU wget (Alpine
# 3.24 ships 1.25) honours these flags. Builder-only, so it never leaks into the
# final image.
ENV WGET_OPTS="--tries=5 --waitretry=10 --timeout=30 --retry-connrefused --retry-on-host-error --retry-on-http-error=429,500,502,503,504"

# Upstream-content fingerprint, computed on the host from cheap source metadata
# (HTTP HEAD ETag/Last-Modified/Content-Length, or the git ls-remote SHA) by
# bin/dataset-checksum and passed in as a build arg. Referenced in the RUN below
# so a real upstream change busts this layer and cascades a rebuild through
# EXTRACT -> TRANSFORM -> LOAD, while an unchanged dataset reuses the registry
# cache. Builder-only, so it never leaks into the final image.
ARG DATASET_CHECKSUM=
RUN echo "dataset checksum: ${DATASET_CHECKSUM}"

# EXTRACT. Shared tools + per-dataset extras, then fetch by URL type and run an
# optional dataset extract hook.
RUN apk add --no-cache \
      bash \
      bzip2 \
      ca-certificates \
      git \
      unzip \
      wget \
      $EXTRA_PREREQS && \
    bash -c ' \
      set -e; \
      case "$EXTRACT_URL" in \
        *.git)    git clone "$EXTRACT_URL" ;; \
        *.tar.gz) wget $WGET_OPTS -qO- "$EXTRACT_URL" | tar -xzf - ;; \
        *)        for u in $EXTRACT_URL; do wget $WGET_OPTS -q "$u"; done ;; \
      esac; \
      h="/usr/local/lib/scripts/${DATASET}/extract"; if [ -f "$h" ]; then "$h"; fi'

# TRANSFORM. Strip the upstream dump'\''s database-level DDL so the data lands in
# the single ${DATASET} database the load step creates, then run an optional
# dataset transform hook.
RUN bash -c ' \
      set -e; \
      for f in $SQL_FILES; do \
        [ -f "$f" ] || continue; \
        grep -ivE "^[[:space:]]*((/\*![0-9]+[[:space:]]+)?(CREATE|DROP)[[:space:]]+(DATABASE|SCHEMA)|USE[[:space:]])" "$f" > "$f.tmp"; \
        mv "$f.tmp" "$f"; \
      done; \
      h="/usr/local/lib/scripts/${DATASET}/transform"; if [ -f "$h" ]; then "$h"; fi'

# LOAD. Assemble the per-dataset init script (create + use the dataset database,
# then concatenate the SQL files), then run an optional dataset load hook to
# ship any data dirs the dump references.
RUN bash -c ' \
      set -e; \
      mkdir -p /docker-entrypoint-initdb.d; \
      INIT="/docker-entrypoint-initdb.d/${DATASET}.sql"; \
      printf "CREATE DATABASE IF NOT EXISTS \`%s\`;\nUSE \`%s\`;\n" "$DATASET" "$DATASET" >> "$INIT"; \
      for f in $SQL_FILES; do cat "$f" >> "$INIT"; echo >> "$INIT"; done; \
      h="/usr/local/lib/scripts/${DATASET}/load"; if [ -f "$h" ]; then "$h"; fi'

# ---------------------------------------------------------------------------
# Final image: thin Alpine MariaDB + the assembled init artifacts only.
# ---------------------------------------------------------------------------
FROM alpine:3.24.4

# Re-declared in this stage so the upstream-content fingerprint can be recorded
# on the final image (visible via `docker inspect`) for observability.
ARG DATASET_CHECKSUM=
LABEL org.opencontainers.image.authors="https://github.com/aa8y" \
      org.opencontainers.image.description="MySQL (MariaDB) images pre-populated with sample datasets for practice and testing." \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.revision="${DATASET_CHECKSUM}" \
      org.opencontainers.image.source="https://github.com/aa8y/docker-dataset" \
      org.opencontainers.image.title="aa8y/mysql-dataset" \
      org.opencontainers.image.url="https://hub.docker.com/r/aa8y/mysql-dataset" \
      org.opencontainers.image.vendor="https://github.com/aa8y"

# MariaDB server plus the mariadb/mariadb-admin clients, from the Alpine
# repository (versions follow the Alpine release; not pinned). zlib, libssl3,
# and libcrypto3 are upgraded on their own to pick up the CVE-2026-4738 fix
# (zlib 1.4-r0) and the OpenSSL 3.5.10-r0 fixes; no broad `apk upgrade`.
RUN apk add --no-cache mariadb mariadb-client && \
    apk add --no-cache --upgrade zlib 'libssl3>=3.5.10-r0' 'libcrypto3>=3.5.10-r0'

ARG DATASET
# A known root password so tests (and users) can connect without scraping the
# random password the entrypoint would otherwise generate. MYSQL_DATABASE must
# be non-empty for the entrypoint to process /docker-entrypoint-initdb.d, and
# names the database the init script loads into.
ENV MYSQL_ROOT_PASSWORD=mysql
ENV MYSQL_DATABASE=${DATASET}

# Server tuning that makes the entrypoint's one-time init-script import (run at
# first container start) much faster; see conf/zz-dataset-fast-import.cnf. The
# Alpine mariadb-common /etc/my.cnf does `!includedir /etc/my.cnf.d`, so
# dropping the file there is all that's needed.
COPY conf/ /etc/my.cnf.d/

COPY --from=builder /docker-entrypoint-initdb.d /docker-entrypoint-initdb.d

COPY docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh

EXPOSE 3306
VOLUME /var/lib/mysql
ENTRYPOINT ["/usr/local/bin/docker-entrypoint.sh"]
