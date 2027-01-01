# Changelog

All notable changes to the TickTick integration for Gladys Assistant.

## [Unreleased]

## [0.2.4] - 2027-01-01

### Security

- The `ws` WebSocket library is updated to 8.23.4, which fixes two denial of
  service vulnerabilities (GHSA-rx28-c24h-x234, GHSA-w7p6-25gg-jppr).

## [0.2.3] - 2026-12-18

### Security

- The Docker image is now based on Alpine 3.25, which fixes the BusyBox and
  OpenSSL vulnerabilities of the previous base image.
- The `ws` WebSocket library is updated to 8.23, which fixes a memory-exhaustion
  denial of service (GHSA-37g9-w4hg-h9qr).
- BusyBox is upgraded in the Docker image, which fixes a heap buffer overflow
  in `wget` (CVE-2026-124747).

## [0.2.2] - 2026-11-30

### Fixed

- The container image is rebuilt on a patched Alpine base (musl 1.2.6-r3,
  zlib 1.3.2-r1), replacing a base affected by published security
  advisories. No functional change.

## [0.2.1] - 2026-10-28

### Changed

- Maintenance release: dependency and build updates, no functional change.

## [0.2.0] - 2026-10-13

### Added

- An **Add task** button on the "TickTick tasks" widget: type a title, pick
  a due day (today or tomorrow), a priority and a list, and the task is
  created in TickTick. Gladys 5.2.0 or later is now required.

## [0.1.1] - 2026-10-09

### Added

- First release: connect your TickTick account (TickTick app and **Connect**
  button), see your overdue and today tasks on a
  "TickTick tasks" dashboard widget, create tasks and list them from scenes,
  and start a scene when a task is due.
- The widget is translated into English and French.
- Requires Gladys 5.1.0 or later.
