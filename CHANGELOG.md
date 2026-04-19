# CHANGELOG

All notable changes to HydrantIQ will be noted here. I try to keep this up to date but no promises.

---

## [2.4.1] - 2026-04-02

- Hotfix for the GIS tile rendering bug that was crashing the map view for anyone with more than ~3,000 hydrant records loaded at once — turns out the CAD layer import was trying to hold the entire geometry set in memory instead of paginating. Fixed. Sorry about that (#1337)
- Flow test entry form now correctly validates static vs. residual pressure fields so you can't accidentally submit them transposed (this was silently corrupting records and I only caught it because a field crew in Riverside flagged weird numbers)
- Minor fixes

---

## [2.4.0] - 2026-03-11

- Added bulk valve replacement scheduling — you can now select a service zone, filter by last-replaced date, and push the whole batch to the maintenance queue instead of doing it hydrant by hydrant. Big one (#892)
- GPS condition reports from mobile now sync in the background even when the field app loses signal mid-inspection; reports are queued locally and flush when connectivity returns. This has been on the list forever
- Reworked the dispatch-facing pressure certification view so out-of-service and flagged hydrants are visually distinct at 2am on a tired monitor — better contrast, clearer iconography
- Performance improvements

---

## [2.3.2] - 2025-12-04

- Fixed an edge case where hydrants installed before 1990 with non-standard thread specs were getting matched to the wrong equipment profiles during inspection import (#441). Older municipalities were seeing phantom compliance failures on hydrants that were actually fine
- The CAD/GIS layer sync now handles coordinate reference system mismatches more gracefully instead of just silently dropping records that don't align to WGS84 — it warns you now, at minimum
- Dependency updates, nothing interesting

---

## [2.3.0] - 2025-09-22

- First pass at the public works dashboard — aggregate views across service zones showing inspection coverage %, overdue flow tests, and open work orders. Still a little rough but usable enough to ship (#788)
- Historical flow test data can now be exported per hydrant as a PDF report suitable for ISO fire suppression rating submissions. Formatting took way longer than it should have
- Tightened up role-based access so field crew accounts can submit condition reports and close work orders but can't touch installation records or zone configuration — this was way overdue