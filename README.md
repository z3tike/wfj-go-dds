# Go Concurrent HTTP Request Manager

A lightweight HTTP request manager written in **Go**, designed to demonstrate Go's concurrency model using goroutines, channels, and atomic operations.

## Features

- **Goroutines:** Runs multiple workers concurrently.
- **Concurrency:** Utilizes Go's lightweight concurrency model.
- **Atomic Operations:** Safely tracks request statistics across multiple goroutines.
- **Channels:** Provides a mechanism for worker lifecycle management.
- **HTTP Client:** Performs HTTP requests and handles response cleanup.
- **Statistics:** Tracks successful and total requests.

## Technologies

- Go (Golang)
- Goroutines
- Channels
- `sync/atomic`
- `net/http`

## Architecture

The application consists of a `DDoS` struct responsible for managing workers and tracking statistics.

Each worker runs independently as a goroutine, while atomic operations ensure thread-safe counter updates.

## Purpose

This project was created as a practical exploration of Go's concurrency capabilities, focusing on parallel execution, synchronization, and resource management.

**Note:** Intended for learning and authorized testing in controlled environments only.
