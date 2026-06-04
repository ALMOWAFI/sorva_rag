# SOP-BMFO-v1.2: Base Material Foreign Object (BMFO) Handling

**Document ID:** SOP-BMFO-v1.2  
**Effective Date:** 2026-01-01  
**Classification:** Internal Quality Standard

## 1. Definition
Base Material Foreign Object (BMFO) refers to any non-conductive foreign material (dust, fiber, laminate chips) located on the base material (FR-4) of the PCB that does not bridge or touch any conductive traces.

## 2. Inspection Criteria
*   **Minor (Acceptable):** Single particle < 0.5mm, located > 2mm from any active conductor.
*   **Major (Review Required):** Particle > 0.5mm or located < 2mm from an active conductor.
*   **Critical (Reject):** Multiple particles indicating station contamination or any particle embedded in the solder mask.

## 3. Rework Procedure
1.  **Visual Verification:** Use a 10x microscope to confirm the object is not a conductive "Spurious Copper" (SC) defect.
2.  **Cleaning:** Attempt cleaning using ESD-safe brush and IPA (Isopropyl Alcohol).
3.  **Re-Inspection:** Perform AOI inspection post-cleaning.

## 4. Station Contamination Rule
If more than 5 BMFO defects are detected on the same production line within a single shift (8 hours), the station (e.g., AOI-04) must be flagged for **Full Station Cleaning** according to `CLEANING-PROCEDURE-AOI-v2.0`.

---
# SOP-PCB-OP-v2.1: Open Circuit (OP) and Conductor Integrity

**Document ID:** SOP-PCB-OP-v2.1  
**Classification:** Critical Electrical Standard

## 1. Definition
An "Open" (OP) is a break in the continuity of a conductive path. This is a critical electrical defect.

## 2. Disposition Rules
*   **Functional Zone:** Any Open found in a designated functional zone (see `TECH-PCB-X100-CONDUCTOR-MAP`) results in immediate **Engineering Escalation**.
*   **Non-Functional Zone:** Opens in test coupons or non-functional margins may be passed with a "Log Only" status if confirmed by a Quality Engineer.

## 3. Rework Policy
Manual copper bridge repair (soldering a jumper wire) is **STRICTLY PROHIBITED** for Class 3 automotive safety-critical boards unless explicitly authorized by the OEM. If the same OP defect recurs in 3 consecutive boards, the line must be stopped for process parameter review.

---
# CLEANING-PROCEDURE-AOI-v2.0: Automated Optical Inspection Station Maintenance

**Document ID:** CLEANING-PROCEDURE-AOI-v2.0  
**Scope:** AOI Station Maintenance

## 1. Summary
Full station cleaning is mandatory when recurring foreign object defects (BMFO/CFO) are detected.

## 2. Procedure
1.  Power down the AOI machine.
2.  Clean the board loading area and conveyor belts with anti-static wipes.
3.  Inspect the camera lens for dust accumulation.
4.  Verify the lighting profile post-cleaning to ensure no calibration drift.

---
# TECH-PCB-X100-REV-B: Product Technical Datasheet

**Model:** PCB-X100  
**Revision:** Rev-B  
**System:** Vehicle Body Control (Medium Safety Criticality)

## 1. Critical Zones
*   **Zone A (Functional):** Center area containing power distribution signal paths (Sensitive to OP/SH defects).
*   **Zone B (Non-Functional):** Peripheral test coupon area (HB/BMFO defects in this area are considered low-risk).

## 2. Material Change Notice
As of 2026, Rev-C uses a new substrate supplier (SUP-077). Sligthly different visual texture is expected and should not be flagged as a defect if traces are intact.
