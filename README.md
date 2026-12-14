# LogPulse

**A high-performance log analyzer implemented in Rust and C++20,
with an experimental comparison of performance and resource usage.**

## Overview

LogPulse is a systems programming project designed to analyze
large server log files efficiently.

The project explores how programming language design,
memory management, file I/O, data structures, and concurrency
influence application performance.

## Objectives

- Build a log analyzer using Rust.
- Implement an equivalent version using C++20.
- Process large log datasets efficiently.
- Measure execution time, memory usage, and throughput.
- Investigate the impact of ownership, borrowing, and concurrency.
- Document and reproduce benchmark results.

## Technology Stack

- Rust
- C++20
- Ubuntu Linux
- Git and GitHub
- Hyperfine and Linux performance tools

## Project Status

Currently in development.

## Planned Architecture

Input File -> Reader -> Parser and Validator ->
Statistics Engine -> Report Generator

## Repository Structure

- `src/`: Rust implementation
- `tests/`: Tests
- `docs/`: Design and technical documentation
- `datasets/`: Dataset instructions
- `benchmarks/`: Benchmark methodology and results

## Research Question

How do Rust's ownership model, memory management approach,
and concurrency mechanisms influence the performance and
resource efficiency of a systems-level application compared
with an equivalent C++ implementation?

## Author

Hemachandran V
