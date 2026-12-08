# PCB Design Workflow Guide

Standard high-level PCB design workflow for TVR electrical hardware, from project initialization and schematic capture through layout, design reviews, manufacturing release, and post-fab tracking. Detailed technical guidelines (DFT/DFM, SI/PI, RF simulation, and layout rules) live in separate dedicated docs.

---

## Overview of Design Phases

| Phase | Gate / Deliverable |
| :--- | :--- |
| **0. Architecture & Alignment** | Project docs folder initialized, cross-team requirements aligned, HLD and simulations done where needed |
| **1. Project Setup** | Altium project created from team template, shared library connected, version control active |
| **2. Schematic Capture** | Mandatory hierarchical schematic, documented sheets, ERC clean, BOM/sourcing checked |
| **3. Schematic Review** | Self-review, Firmware pinout clearance, and peer/lead Altium comments resolved before layout |
| **4. PCB Setup & Placement** | Fab stackup and rules verified, Mechanical clearance on mounting/connectors, routing-aware priority placement |
| **5. Routing & Polish** | Priority-ordered routing, unbroken GND plane (no routing on GND), pours, and silkscreen complete |
| **6. Layout Review & DRC** | Zero unwaived DRC errors, 3D STEP Mechanical fit check, self-review, and official design review |
| **7. Review Iteration & Closure** | All Altium review comments discussed, implemented, replied to, re-reviewed, and resolved |
| **8. Manufacturing Release** | OutJob package generated, independent Gerber/drill inspection, BOM/CPL verified, Altium release created |
| **9. Post-Fab & Bring-Up** | Post-fab review and defect log maintained, bring-up test plan executed, retrospective written |

---

## Phase 0: Architecture & Cross-Team Alignment (Before Opening Altium)

Clarify system boundaries and initialize documentation before starting schematics:

1. **Initialize the project docs folder:** Create your board folder under the current season's hardware docs using the standard folder structure:

    ```text
    <ProjectName>_<BoardName>_V<version>.<rev>/
    ├── project-log.md              # Copied from Templates/project-log.md
    ├── self-design-reviews.md      # Running log of self-review findings and fixes
    ├── post-fab-defects.md         # Copied from Templates/post-fab-defects-template.md
    ├── retrospective.md            # Lessons learned after bring-up
    ├── reference-resources/        # Datasheets, app notes, reference papers
    ├── simulations/                # LTspice / RF / thermal simulations
    │   └── spice-models/           # Manufacturer SPICE and S-parameter models
    └── <subsystem design docs, block diagrams, or spreadsheets>
    ```

2. **Start a Project Log:** Copy the [Project Log Template](../Templates/project-log.md) into your board folder and capture decisions, part choices, and mistakes as you work.
3. **Draw a High-Level Block Diagram (HLD) when needed:** A standalone HLD is not strictly required for every board (the root sheet of a hierarchical schematic serves as the board-level block diagram), but it is **mandatory** for complex or custom subsystems (for example custom RF/telemetry chains or multi-rail power architectures).
4. **Align with Firmware & Controls early:**
   - Confirm functional requirements, communication interfaces, programming/debug access, and any subteam-driven constraints (such as sensor placement or data logging needs).
   - If the board includes an MCU, develop the MCU configuration (for example STM32CubeMX `.ioc`) alongside the schematics. Create a dedicated pin assignment document for high-pin-count MCUs or complex inter-board connectors.
5. **Align with Mechanical early:**
   - Confirm board outline, mounting hole sizes/locations, keepout zones, vertical stack clearance, connector types/orientations, and harness exit directions.
6. **Simulate custom or high-risk circuit blocks:**
   - Run simulations or analytical calculations for anything custom or high-risk, including high-power stages (such as motor drivers/ESCs), custom analog/filtering/protection circuits, and **all custom RF front ends**. Standard COTS/reference chains (such as a basic GNSS receiver front end) generally do not need custom simulation.
   - For RF front-end simulations, follow the dedicated [RF Simulation Workflow](rf-simulation-workflow.md) guide.

---

## Phase 1: Altium Project Setup & Version Control

- **Start from the TVR Altium Project Template:** Create the project from the team template so standard stackup presets, design rules, sheet templates, and OutJobs are preconfigured with minimal manual setup.
- **Project naming convention:**  **`ProjectName_BoardName_V<version>.<rev>`** (for example `Ulysses_FC_V3.0` or `Ulysses_ESC_V1.0`).
- **Component library:** Only use components from the shared team library. If a required part is not available, add it to the library referencing the [Altium Library Workflow Guide](altium-library-workflow.md).
- **Version control hygiene (Altium 365):**
  - Make **regular commits with clear, descriptive commit messages** throughout the design (for example after finishing a schematic sheet, placement pass, routing pass, or review fix).

---

## Phase 2: Schematic Capture

- **Hierarchical schematics are mandatory:** Set the Net Identifier Scope to **Hierarchical** in Altium (`Project -> Project Options -> Options`). Use a **top-level root sheet** that acts as a clear system block diagram, with dedicated child sheets for each functional subsystem (for example Power, MCU, Sensors, Interfaces, RF, Connectors). Do **not** place circuit components on the top-level sheet: only sheet symbols, mounting holes, fiducials, and global test points (such as `GND` or `+3V3`).
- **Document for a stranger:** Write schematics so a reviewer who has never seen the board can follow the design intent. Keep signal flow clean and include inline notes for rail voltages, expected currents, addresses, key calculations, DNP reasoning, any deviations from manufacturer recommendations, and anything implemented out of the ordinary.
- **Include visual context:** Embed reference images directly on schematic sheets for connectors, shields, modules, and specialized components so reviewers can immediately see physical form factor, keying, and orientation.
- **Apply team DFT/DFM and schematic guidelines:** Include test points, debug/isolation provisions, and datasheet-verified interfaces and protection (see [DFT/DFM & Schematic Guidelines](dft-dfm-schematic-guidelines.md)).
- **Check sourcing early:** Verify key parts against distributor stock, pricing, and lead times before committing to a layout.
- **ERC Gate:** Run **Project -> Validate PCB Project (ERC)** and resolve every error and unintended warning before requesting review.

---

## Phase 3: Schematic Design Review (Gate Before Layout)

Do not begin PCB layout until the schematic has passed review:

- [ ] Power architecture, rail ratings, and supporting passives verified.
- [ ] Pinout checked against the MCU `.ioc` and pin assignment doc (if applicable) with **Firmware clearance** signed off.
- [ ] Cross-sheet ports, net names, and power labels checked for typos.
- [ ] Connector pinouts, keying, and mating orientations verified against mating boards or harnesses.
- [ ] Preliminary BOM reviewed for part availability, stock, and budget.
- [ ] Self-review completed, followed by a peer/lead schematic review using **Altium Comments**.
- [ ] Every Altium review comment addressed: reply explaining what was implemented, click **Resolve** once the change is in place, and re-run ERC cleanly before starting layout.

---

## Phase 4: PCB Setup & Component Placement

1. **Verify stackup and design rules:** Confirm the project template's stackup, layer count, impedance profiles (if needed), and manufacturing rules match the target fabricator before routing.
2. **Apply mechanical constraints & get Mechanical clearance:** Get board outline, mounting, and keepout constraints from Mechanical, then send the PCB 3D STEP model (or sync via MCAD/ECAD CoDesigner) to get **Mechanical clearance** on mounting holes, connectors, and enclosure/stack fit.
3. **Place components in priority order (routing-aware):**
   - **Sensitive and critical subsystems first:** Prioritize placement of sensitive or constrained circuits (for example custom RF front ends, precision analog circuits, high-current power stages, or position-constrained sensors like IMUs), partitioning functional domains (power, digital, analog, RF) to minimize interference.
   - **Supporting passives, connectors, and general parts next:** Place remaining components around the critical blocks while respecting Mechanical clearances.
   - **Think about routing during placement:** Mentally plan how each critical trace and bus will route as you place components, and adjust placement and part orientation proactively to keep routes short, clean, and uncongested.

---

## Phase 5: Routing & Polish

1. **Route in priority order:** Route the most sensitive and constrained nets first (RF/controlled impedance, high-speed buses and clocks, sensitive analog, high-current power paths), then route general low-speed digital I/O.
2. **Unbroken GND plane:** Maintain an **unbroken GND reference plane with no routing on GND planes**, and follow the [SI/PI & Layout Guidelines](si-pi-layout-guidelines.md) for stitching vias, thermal vias, and copper pours.
3. **Silkscreen & assembly polish:** Clean up reference designators, Pin 1 indicators, polarity markings, connector/test-point labels, board name, revision, and date so everything remains legible after assembly.

---

## Phase 6: Layout Review & DRC

Before moving to review closure:

- [ ] **DRC clean:** Zero unwaived Design Rule Check errors.
- [ ] **3D inspection & Mechanical fit check:** Inspect the board in Altium 3D view (`3`), export a 3D STEP model, and get **Mechanical clearance** on enclosure, mounting, connectors, and stack fit.
- [ ] **Self-review logged:** Perform a subsystem-by-subsystem self-review and record findings in `self-design-reviews.md`.
- [ ] **Official design review:** Present the schematics, layout, and BOM in an official peer/lead design review, capturing all feedback as **Altium Comments**.
- [ ] **Assembly feasibility check:** Confirm PCBA rules/costs or in-house assembly feasibility for the chosen packages and layer count.

---

## Phase 7: Review Iteration & Closure

Design review is an iterative gate, not a one-shot check:

1. **Discuss and triage feedback:** Review every **Altium Comment** from the official design review and agree on the resolution for each item.
2. **Implement changes and reply:** Apply all schematic, layout, BOM, and mechanical updates, re-run ERC and DRC, reply to each Altium comment with what was implemented, and click **Resolve**.
3. **Re-review until cleared:** Hold follow-up peer/lead reviews on the updated design and repeat the implement-and-verify loop until zero unresolved Altium comments remain and the board is signed off for design freeze.

---

## Phase 8: Manufacturing Release

Generate manufacturing outputs using the preconfigured **Output Job (`.OutJob`)** from the project template so releases stay consistent and repeatable:

| Output | Details to Verify |
| :--- | :--- |
| **Gerbers (RS-274X / X2)** | All copper layers, top/bottom solder mask, paste mask, silkscreen, and board outline/keepout |
| **NC Drill (Excellon)** | PTH and NPTH drill files matching Gerber units and format |
| **BOM** | Designator, Quantity, Comment/Value, MPN, distributor PN (for example LCSC `C#`), Footprint; DNP parts clearly excluded or flagged |
| **Pick-and-Place (CPL)** | Component centroids and rotations verified against fabricator conventions (check in the fab placement viewer) |
| **Documentation Package** | Schematic PDF, Top/Bottom Assembly Drawings, and 3D STEP model |

!!! danger "Always Inspect Gerbers in an Independent Viewer"
    Before placing the order, inspect the generated Gerber and drill ZIP in an independent viewer (such as the fabricator's online viewer or KiCad GerbView) to verify board outline, drill alignment, copper pours, solder mask openings, and silkscreen legibility.

- Publish a formal **Altium release** (and archive the exact frozen fab ZIP, BOM, and schematic PDF) so the fabricated revision is always traceable.

---

## Phase 9: Post-Fab Review, Bring-Up & Retrospective

Review continues after the fab order is placed:

1. **Post-Fab Review & Defect Tracking:** Keep reviewing the frozen files while boards are in fabrication. Immediately log every defect found after fab using the [Post-Fab Defects Template](../Templates/post-fab-defects-template.md) with severity, mitigation for the current board, next-rev fix, and root-cause lesson.
2. **Bring-Up Test Plan:** Write and execute a staged bring-up test plan before powering the board, verifying rails and subsystems incrementally.
3. **Retrospective:** Once bring-up completes, fill in `retrospective.md` so next-rev fixes and process lessons carry forward to future boards.

---

## Related Workflows & Templates

- [Altium Library Workflow Guide](altium-library-workflow.md)
- [Project Log Template](../Templates/project-log.md)
- [Post-Fab Defects Template](../Templates/post-fab-defects-template.md)
- [RF Simulation Workflow](rf-simulation-workflow.md)
- [DFT/DFM & Schematic Guidelines](dft-dfm-schematic-guidelines.md)
- [SI/PI & Layout Guidelines](si-pi-layout-guidelines.md)
