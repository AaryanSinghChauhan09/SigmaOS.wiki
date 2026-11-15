# SigmaOS-rdbms-apache

This page documents the `SigmaOS-rdbms-apache` component in the SigmaOS ecosystem.

## Repository

- [https://github.com/AaryanSinghChauhan09/SigmaOS-rdbms-apache](https://github.com/AaryanSinghChauhan09/SigmaOS-rdbms-apache)

## Description

Apache ecosystem RDBMS connectors & analytics bridges for SigmaOS, providing path algebra, URI resolution, query compilation, and catalog bridges for Apache Hadoop HDFS, Spark, Kafka, Hive, and Iceberg.

## Architecture & Verification

- **Language:** Rust (`#![forbid(unsafe_code)]`, zero external dependencies).
- **Tests:** 8 unit tests in AAA pattern with zero warnings.
- **CI Status:** GitHub Actions passing `success` with `-D warnings`.
- **Branch:** `main` (single branch, 0 open PRs).
