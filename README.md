# Longhorn Racing Solar — Chassis & Ergonomics Engineering

Fabrication-heavy, hands-on engineering on a 4130 chromoly space-frame solar race car built for FSGP/ASC competition: welding jigs, driver-qualification tooling, structural reinforcement, ergonomics redesign, and a 10+ drawing GD&T package.

**Role:** Chassis & Ergonomics Engineer · Longhorn Racing Solar
**Timeline:** Aug 2025 – Present (ASC/FSGP build cycle)
**Tools:** SolidWorks, GD&T (ASME Y14.5), FDM, TIG welding, manual mill, manual drill press

> **Note:** the car is a team effort — this repo documents my individual contributions.

![LHR5 solar car](images/01.jpg)

## Welding jigs — repeatability

Misaligned tube joints compound across a chassis: a fraction of a degree at one node propagates into fit-up problems at every subsequent joint. I designed, 3D-printed, and validated two welding jigs that constrain both tube ends and the joint angle — eliminating per-joint re-setup and cutting setup time ~50% against documented prior build logs.

## Force-instrumented driver-qualification jig

ASC/FSGP scrutineering requires a dynamic brake test at a minimum average deceleration of 4.72 m/s². Worked back through the master-cylinder sizing and pedal ratio, that demands a sustained pedal force on the order of ~200 N from the seated position. Co-designed and built a jig that constrains a candidate driver to the car's exact seated geometry and measures leg force on the pedal interface via an integrated scale — turning an informal "does this person fit" check into a documented, pass/fail qualification protocol.

![Driver qualification session](images/02.jpg)
![Seat jig CAD](images/03.jpg)

## Structural reinforcement — handbrake triangulation

The handbrake rod was slipping under load at a single-point weld. The fix: a triangulated welded bracket that converts a bending-dominant load path into tension/compression, which the tube section handles far more efficiently. Held through the remainder of the build and test cycle.

## Ergonomics — steering wheel & pedal box

Mapped finger-placement data across all candidate drivers, identified the consistent-contact envelope, and repositioned the steering-wheel buttons so all controls fall within the natural grip — no hand repositioning at speed. Corrected misaligned, undersized pedal-box holes on the manual mill and drill press, bringing pedal throw within spec across driver profiles.

![Redesigned steering wheel](images/04.jpg)

## GD&T drawing package

10+ ASME Y14.5-2018 drawings for battery-box mounting tabs, gussets, and structural attachments — tolerances tight enough for repeatable weld fit-up, achievable on the team's shop-floor tooling.

![Battery box tab](images/05.jpg)
![Top left gusset](images/06.jpg)
![Bottom left gusset](images/07.jpg)
![Structural tab](images/08.jpg)

## Takeaway

Fabrication is where design gets stress-tested. Every misaligned hole and slipping bracket is a design failure surfacing on the build floor — the useful engineers on a car program move fluently between CAD, the machine shop, and the weld table.
