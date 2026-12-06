# POST-FAB DEFECTS

Running log of defects found after fabrication. Capture immediately on discovery,
before fixing or moving on. Every entry gets a mitigation for THIS board and an
action for the next rev, so "not fixed here" is always a decision, not an oversight.

Entries are grouped by severity, most severe first. Within a severity, newest at top.

**Board:** Ulysses Backplane V1.0   
**Fab order date:** 28/11/2026   
**Log started:** 06/12/2026     
**Maintainer:** Kenneth Lew, Gugan Sivakumar    

---

## Tags

**Severity**
- **Critical:** board will not function, is unsafe, or blocks bring-up. Address before use.
- **Major:** a subsystem is impaired or needs rework to work correctly.
- **Minor:** works with a mitigation (DNP, bodge, firmware workaround); fix cleanly next rev.
- **Cosmetic:** silk, label, or aesthetic; no functional impact.

**Status**
- **Open:** found, not yet mitigated.
- **Mitigated:** handled on this board (DNP, bodge, or workaround in place).
- **Mitigation-Planned:** If and when need arises, will be mitigated.
- **Deferred:** intentionally not touched on this board; fix in next rev only.
- **Fixed-next-rev:** correction captured in the next rev source files.

**Priority**
- **High:** Will likely be used immediately or near future. Need to be functional after bring up.
- **Medium:** May not be used in near future but will be used eventually. Rework some time after bring up, when needed is accepetable
- **Low:** Will likely not be used in near future but may be used in eventually. Rework if and when subsystem is needed. 
---

# CRITICAL

_None found._

---

# MAJOR

### M001: BMS IC (BQ76942) sourcing issue, drop-IN replacement needs rework
- **Date found:** 01/12/2026
- **Status:** Mitigated
- **Subsystem:** BMS
- **Subsystem-Priority:** Low
- **Description:** BMS IC (BQ76942) especially I2C variant is out of stock across all major suppliers. Found one drop in replacement but still needs some rework which could have been done on schematic itself to make it compatable with all of TI's BQ769xx series IC with TQFP-48 package, there is post on this in TI forum (https://e2e.ti.com/support/power-management-group/power-management/f/power-management-forum/1166147/bq76942-using-bq76942-and-bq76952-alternatively?tisearch=e2e-sitesearch&keymatch=BQ76942%20BQ76952_)
- **Root cause:** Should have kept track of stock for major IC's and not release the board until stock is confimed
- **Impact on this board:** Needs a bit of rework but no impact otherwise
- **Mitigation (this board):** Short all NC pins to its adjacent higher VCELL pin, just assemble board as usual and short the pins using iron after that 
- **Fix (next rev):** Short it in schematic itself so it will be compatable with all of TI's BQ769xx series IC with TQFP-48 package
- **Process lesson:** Do not release a board before finalizing BOM and sourcing.
- **Technical lesson:** A lot of IC's pinout is often standardized across a product line, consider designing to be compatable with multiple IC options as standard practice.
- **Mitigation Verification Plan:** Continuity test the shorted pins and verify the pinout properly.
- **Mitigation Result**:

# MINOR


---

# COSMETIC

_None found._

## Next Rev action list (rolled up from above, most severe first)

- M001, CAN TXD/RXD straight-through
- m001, RF-line TVS: higher VRWM, low-cap part

## Process lessons (carry forward, not board-specific)
Patterns behind the defects, so the same mistakes does not occur again.

- Question everything and Never use something you do not understand

- Properly review even the simplest and straight forward section