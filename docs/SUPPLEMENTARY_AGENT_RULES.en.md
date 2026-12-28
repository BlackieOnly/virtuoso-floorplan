# Supplementary Layout Rules (Appended Prompt)

> **中文版本**: [docs/SUPPLEMENTARY_AGENT_RULES.md](SUPPLEMENTARY_AGENT_RULES.md)

## How to Use

This document provides a set of **battle-tested supplementary engineering rules** (covering Common Requirements, Analog Layout, and Digital Layout) that significantly improve pin-landing accuracy, single-component power connectivity, differential matching symmetry, and audit rigor on medium-to-large IC layouts.

1. Open the Virtuoso Floorplan browser workbench and click **`Agent Rules`** in the top-right header;
2. Keep the 7 built-in General Rules intact, then **copy and paste the entire block below immediately after the existing General Rules**;
3. Click **`Save Rules`** (persisted to `agent-rules.en.md` in your workspace) so they are sent automatically with every subsequent `Auto Floorplan`, `Auto Routing`, or signoff request.

> Tip: If you use the Chinese UI (`agent-rules.zh.md`), copy the [Chinese supplementary rules](SUPPLEMENTARY_AGENT_RULES.md) and paste them after the built-in Chinese General Rules.

---

## Copy-and-Paste Prompt Block

```markdown
[Supplementary Layout Rules]
Always apply the Common Requirements first. Add the Analog Layout rules for analog circuits, and the Digital Layout rules for digital circuits. For mixed-signal designs, apply each set by functional partition and verify cross-domain power rails, interface voltage levels, clock coupling, and return paths. Perform only the action requested in this turn: reserve routing channels during floorplanning, and run full connectivity verification during routing. Preserve locked blocks, read-only subcells, and existing permission boundaries.

[Common Requirements]
1. Before editing, expand all buses, arrays, and parallel units from the netlist. List every required net's instances, terminals, external ports, and power domains, and separately list intentionally floating terminals. Record the expected target, actual connection, and evidence for each item. The verification denominator must come from the netlist—completely unrouted nets must still be counted.
2. Locate pins using calibrated or library-true pin layers and geometries. Distinguish local origin, placement boundary (`prBoundary`), and actual geometry bounding box. Compose mirror, rotation, and translation hierarchically and cross-check with two asymmetric pins. If bounding boxes disagree, inspect origin and offset—never scale pin coordinates by bounding box ratio. When data is missing, you may do a preliminary placement with explicitly labeled assumptions, but never count estimated pin landings as verified.
3. Verify one representative unit first; if mirrored or rotated, verify one transformed unit as well before batch-replicating. Emit inspectable, rollback-safe candidates in stages. On any check failure, pinpoint the exact instance, terminal, layer, and coordinates, and re-read from the saved files to re-verify after fixing.
4. After routing, run pre-DRC checks and then an independent connectivity audit. Where built-in checks lack coverage, write read-only verification scripts within permitted scope to build a connectivity graph from actual terminal, metal, and via geometries. Connect same-layer edges only on valid physical contact, and cross-layer edges only via matching vias with valid landing and enclosure on both layers. Traverse each net from source to all mandatory terminals, and also check for islands, floating stubs, and inter-net shorts. Passing over a device bbox, matching net names, cross-layer projection overlap, or zero pre-DRC violations do NOT individually prove electrical connectivity.
5. On delivery, report required counts, passed counts, failures, and unverified items separately. Compare item-by-item against the pre-edit baseline to distinguish pre-existing vs. newly introduced violations—never relax check rules or subtract raw counts. Fix misconnections, missing connections, and new hard violations first before optimizing performance or area. Re-check after each optimization pass; if new errors appear, fix them or roll back to the last clean candidate.

[Analog Layout]
1. Identify device roles along signal, feedback, bias, and clock paths. Choose mirror, interdigitated, or common-centroid placement based on electrical matching and ratio. Establish symmetry axes from key paired ports, and verify weighted centroids, axis offsets relative to ports, orientation, edge environment, and well proximity. Place high-impedance nodes and input pairs close to their actual connecting terminals.
2. Audit every physical unit terminal-by-terminal. For MOS devices, verify G, D, and S contact paths to gate or diffusion separately, and verify B well/substrate ties and their power domain. For resistors and capacitors, inspect real terminal shapes and internal blockages at each end. Metal crossing over gate or diffusion does NOT substitute for contacts. Confirm each terminal individually even when multiple terminals share a net. Verify every guard ring is closed, contacted, and tied to the correct supply return.
3. Route differential pairs along matched source-to-load paths, comparing per-layer length, width, via count, branching, return path, and neighbor coupling. For long trunks, compare segmented taps vs. local fanout; eliminate asymmetric detours first rather than lengthening sensitive nodes just to match lengths. Keep clock and switching lines away from high-impedance nets and minimize long parallel runs. When shielding is needed, verify the shield ties to a quiet reference net.
4. Report centroid delta and axis offset for critical matched groups, plus per-layer length delta and via-count delta for critical branches. Without parasitic extraction, report strictly geometric metrics.

[Digital Layout]
1. Recover data flow, bit ordering, fanout, and clock/reset/enable relationships from the netlist. Place registers, combinational logic, and buffers according to true pin locations of adjacent stages. For repetitive structures, quickly compare linear, folded, and multi-row layouts considering critical path, congestion, aspect ratio, routing channels, and pin accessibility—do not pick solely by HPWL.
2. Plan power delivery first. Place cells in library-allowed row orientations and inspect power-rail polarity, abutment continuity, and cross-row straps row by row. Trace from each supply entry to every standard cell and hierarchical block's VDD, VSS, and required body ties. After row wrapping, rotation, or mirroring, verify every rail segment actually connects back to the main trunk. Report every power island and its affected instances individually—never stop at checking that a rail merely touches a cell.
3. Reserve clock, high-fanout control nets, and key data channels before routing local nets. Check each driver and all loads, paying special attention to mirrored rows, folding points, bus MSB/LSB ends, cross-row branches, and final outputs. Connect on true pin layers while respecting internal cell blockages; never guess pins from cell centers or fixed width ratios.
4. On delivery, report connected-component counts, unreachable loads, and missing ports for VDD, VSS, clock, and control nets. Report critical-path wirelength, layer transitions, and congestion hotspots. Without timing or IR-drop analysis, explicitly mark them as unverified.
```
