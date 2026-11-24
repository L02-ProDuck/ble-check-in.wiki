# Development Approach

The team develops the product incrementally across three course assignments. Tasks are derived from the agreed MVP scope, user stories (`US01–US08`), critical assumptions, and validation findings.

# Milestones

## M1 — Project Foundation (Assignment 1 — Done)

- Finalize project direction and critical assumptions.
- Complete initial online user survey (GĐ1) and alternative solution analysis.
- Define the MVP scope, user stories (`US01–US08`), and critical user flows.
- Set up the GitHub organization (`L02-ProDuck`), repository, issues, and Wiki.

## M2 — Product Design, Prototyping & Validation (Assignment 2 — Done)

- Review and refine the MVP scope and user flows against Assignment 1 findings (`Trang 5`).
- Establish the Figma design system (`BLE · Design System`) and complete 84 high-fidelity mobile screens (`33` Student + `51` Organizer).
- Wire the interactive Figma prototype with 4 starting points (`P1–P4`) covering happy paths, QR fallback, manual check-in, and error/recovery states.
- Conduct usability testing on mobile with 3 external participants (`P1–P3`) and apply 3 concrete design fixes (`U1`, `U2`, `U3`) on Figma (`Trang 6`).
- Publish the Behance product design case study and the product landing page via `L02-ProDuck/ble-check-in`.

## M3 — Core MVP Development (Assignment 3 — In Progress)

- Consolidate the Expo / React Native mobile prototype (initiated in `SonTrinh235/BLE_Checkin`) with the NestJS backend / Firebase setup under `L02-ProDuck/ble-check-in`.
- Align organizer navigation between the Figma design (4 dedicated tabs) and the mobile implementation (role-based tools per club).
- Implement full permission handling (Android 11 / 12+ and iOS), offline check-in sync, session closing, and CSV export.

## M4 — Field Testing and Evaluation (Assignment 3 — Planned)

- Complete the deferred Assignment 1 validation steps: organizer interviews (`GĐ2`) and two-device real-world BLE RSSI testing (`GĐ3`).
- Validate the end-to-end check-in flows on physical devices, record defects, and update the landing page for final release.

# Task Tracking

The GitHub Issues board ([L02-ProDuck/ble-check-in/issues](https://github.com/L02-ProDuck/ble-check-in/issues)) is used to track tasks, ownership, and status (`Backlog -> To Do -> In Progress -> Review -> Done`).