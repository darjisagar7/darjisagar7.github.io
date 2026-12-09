---
title: "Migrating from QLDB to DynamoDB at 750 TPS — and saving $8k a month"
date: 6 December 2026
read: 6 min read
tags: AWS, DynamoDB, Migration
---

At AWS we moved a large-scale data system off QLDB onto DynamoDB, replaced Lambda with ECS Fargate, and removed a Glue crawler dependency along the way.

At AWS, I migrated a large-scale data system from QLDB to DynamoDB. The headline numbers are simple — 750 TPS, $8,000 a month saved — but the work underneath them is where the lessons are.

## Why move at all
The old system carried pieces that no longer earned their keep: Lambda in a path that needed steadier throughput, and a Glue crawler dependency that added cost and moving parts. A migration is only worth doing if the target system is simpler to run, not just newer.

## What changed
- **DynamoDB as the store**, modelled for the access patterns the service actually uses, at 750 TPS.- **Lambda replaced with ECS Fargate** for the compute layer — a better fit for sustained, predictable load.- **Glue crawler dependency removed**, cutting both cost and a failure mode.
## What I took from it
Most of the saving did not come from the database swap alone. It came from questioning every component in the old path and deleting the ones that were only there by history. That is the pattern I keep reusing: the cheapest, most reliable component is the one you remove.
