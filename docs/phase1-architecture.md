# Phase 1 Architecture

## Goal

Build a beginner-friendly distributed storage system that can:

- split files into chunks
- distribute chunks across nodes
- recover from node failures

## Why Start With Replication Instead of Erasure Coding

Replication is easier to debug and understand.
It helps build the foundation before advanced mathematical recovery systems.

## Why Use Round Robin Distribution

Round Robin spreads chunks across multiple nodes.
This improves resilience because one node failure does not destroy all chunks.