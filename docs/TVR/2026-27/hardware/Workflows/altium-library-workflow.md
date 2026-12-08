# Altium Library Workflow Guide

Standard high-level workflow for adding, verifying, and updating components (schematic symbols, PCB footprints, and 3D models) in the shared TVR Altium library.

!!! warning "Golden Rule: Always Verify Against the Official Datasheet"
    Never trust third-party symbols, footprints, or 3D models blindly (Manufacturer Part Search, Ultra Librarian, SnapEDA, or LCSC/EasyEDA imports). Every new or imported component **must be verified pin-by-pin and dimension-by-dimension against the official manufacturer datasheet** before publishing to the shared library.

---

## Overview of Library Steps

| Step | Action / Gate |
| :--- | :--- |
| **1. Search & Sourcing** | Check shared library for duplicates; verify stock, lifecycle, and official datasheet |
| **2. Naming & Parameters** | Follow team naming conventions and fill in all required BOM/distributor fields |
| **3. Symbol** | Build or verify symbol on a 100 mil grid with functional pin grouping and accurate electrical types |
| **4. Footprint & 3D Model** | Build or verify land pattern (Top View), Pin 1 indicator, courtyard, origin, and aligned 3D STEP model |
| **5. Verification & Review** | Complete the verification checklist; peer check high-pin-count, fine-pitch, or critical parts |
| **6. Publish & Maintain** | Commit/save to the shared library with a clear message; never silently break existing shared parts |

---

## 1. Search & Sourcing Check

1. **Search the shared library first.** Reuse existing verified parts instead of creating duplicates.
2. **Verify sourcing before building the part:**
   - Check stock, unit price, MOQ, and lifecycle status (avoid NRND or obsolete parts) at your target distributor (LCSC, DigiKey, Mouser, or global sourcing).
   - Confirm an **official manufacturer datasheet** with full pinout and package drawings is available. Do not add parts that lack an official datasheet.
   - Verify package size against assembly constraints (hand assembly vs PCBA).

!!! danger "Imperial vs Metric Package Trap"
    A metric `0603` passive is an **imperial `0201`**, not an imperial `0603` (metric `1608`). Always verify physical pad dimensions in millimeters against the datasheet.

---

## 2. Naming Conventions & Required Parameters

Keep library entries consistent and searchable so BOM generation requires minimal manual cleanup:

| Component Type | Component Name Format | Footprint Name Format | Examples |
| :--- | :--- | :--- | :--- |
| **ICs & Active Parts** | Exact Manufacturer Part Number (MPN) | `<PKG>-<Pins>_<BodySize>_P<Pitch>[_EP]` | `QFN-48_7x7mm_P0.5mm_EP`, `SOIC-8_3.9x4.9mm_P1.27mm` |
| **Passives (R, C, L)** | `<TYPE>_<ImperialPkg>_<Value>_<Rating/Tol>` | `<TYPE>_<ImperialPkg>` (or IPC name) | `RES_0402_10k_1%`, `CAP_0402_100nF_16V_X7R`, `IND_0603_220nH` |
| **Connectors** | `CONN_<MPN>_<PinCount>P_<Pitch>` | `CONN_<MPN>_<Orientation>` | `CONN_JST-GH_4P_1.25mm` |
| **Mechanical / Shields** | `MECH_<MPN>_<Dimensions>` | `MECH_<MPN>_<Dimensions>` | `MECH_SHIELD_16x16mm` |

Use the exact orderable MPN (including package and temperature suffix) and fill in all required parameters:

| Parameter | Requirement | Notes |
| :--- | :--- | :--- |
| **Designator** | Required | `U?`, `R?`, `C?`, `L?`, `D?`, `Q?`, `J?`, `FB?`, `TP?` |
| **Comment / Value** | Required | Displayed on schematic (value/tolerance for passives, MPN for ICs) |
| **Description** | Required | Short functional summary including key rating and package |
| **Manufacturer** | Required | Official manufacturer name |
| **Manufacturer Part Number** | Required | Exact orderable MPN |
| **Supplier & Supplier PN** | Recommended | Primary distributor and part number (for example LCSC `C#`) |
| **Datasheet** | Required | Link to the official manufacturer datasheet PDF |
| **Ratings (Passives)** | Required for R/C/L | Voltage rating, dielectric (`C0G`/`X7R`/`X5R`), tolerance, power or current rating |

---

## 3. Schematic Symbol Creation

- **Grid discipline:** Always place pins on a **100 mil (2.54 mm)** grid so schematic wires connect cleanly without off-grid ERC errors.
- **Functional grouping:** Group pins by function rather than physical package order (power at top, GND at bottom, inputs on left, outputs on right; use logical multi-part symbols for large MCUs or high-pin-count connectors).
- **Electrical types & active-low naming:** Set accurate pin electrical types (`Input`, `Output`, `I/O`, `Power`, `Passive`) so ERC catches real wiring errors, and follow datasheet active-low naming consistently.
- **Exposed Pads (EP):** Always include thermal/exposed pads and shield tabs as explicit symbol pins and verify their required net connection in the datasheet.
- **Pin-by-pin verification:** Cross-check every pin number, name, and function against the datasheet pinout table for the exact package.

---

## 4. PCB Footprint & 3D Model

- **Land pattern source:** Use the datasheet Recommended Land Pattern first, or Altium's IPC Compliant Footprint Wizard verified against the package mechanical drawing.
- **Top View vs Bottom View:** Always double-check whether the datasheet terminal drawing is Top View or Bottom View; PCB footprints are always drawn from the **Top View**.
- **Exposed / Thermal Pads (EP):** Follow datasheet guidance for solder mask openings and segmented paste mask patterns so large pads reflow cleanly without floating the IC.
- **Pin 1, silkscreen & courtyard:**
  - Place a Pin 1 indicator on the silkscreen **outside** the component body (visible after assembly) and on the assembly layer.
  - Keep silkscreen clear of all copper pads and solder mask openings.
  - Define a closed courtyard around the body and pads for placement clearance checks.
- **Origin & rotation:** Place the origin at the component centroid (standard for pick-and-place CPL) and use consistent IPC-7351 zero-degree orientation.
- **3D STEP model:** Attach and align an accurate 3D STEP model; verify pad alignment, Pin 1 orientation, component height, and connector mating direction in 3D view (`3`).

---

## 5. Verification & Release Checklist

Complete this checklist before committing or publishing any new or modified library part:

- [ ] Official manufacturer datasheet verified (not only a distributor summary).
- [ ] Symbol built on a 100 mil grid with pin count, numbers, names, and electrical types matched 1:1 to the datasheet.
- [ ] Exposed pads (EP) or shield tabs included in both symbol and footprint, with appropriate paste mask handling.
- [ ] Footprint dimensions, pitch, and Top View pin numbering verified against the datasheet land pattern.
- [ ] Pin 1 marker visible outside the component body, silkscreen clear of pads, and courtyard defined.
- [ ] 3D STEP model attached, seated on the board plane, and aligned with Pin 1 and pads.
- [ ] All required parameters (MPN, Description, Manufacturer, distributor PN, passive ratings, Datasheet) populated.
- [ ] Peer check completed for high-pin-count, BGA/QFN, RF, or custom connector parts.

---

## 6. Publishing & Updating Existing Parts

- **Commit/publish with clear messages:** State the MPN and what was added or changed (for example `Add <MPN> symbol, footprint, and 3D model` or `Fix Pin 1 silkscreen on <Footprint>`).
- **Editing existing shared parts:** Treat edits to existing footprints or symbol pin mappings carefully, as they affect other team projects. Communicate breaking changes (or create a new versioned part) rather than silently altering a shared component in use.

For how library parts integrate into schematics, layout, reviews, and fabrication, see the [PCB Design Workflow Guide](pcb-design-workflow.md).
